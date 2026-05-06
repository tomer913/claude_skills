# Skill: Drag and Drop Kanban with @dnd-kit

## What this solves
A mobile-friendly kanban board where users can drag tasks between columns to change status, with optimistic UI updates.

## When to use
- Kanban board UI
- Any sortable list where dragging changes data
- Need touch support (mobile)

## When NOT to use
- Simple status change is enough → use a dropdown
- Complex nested drag and drop → consider react-beautiful-dnd

## Stack / Dependencies
```bash
npm install @dnd-kit/core @dnd-kit/sortable @dnd-kit/utilities
```

## The Pattern

### Step 1 — Dashboard with DndContext
```typescript
'use client'
import { 
  DndContext, DragEndEvent, DragOverlay, DragStartEvent,
  PointerSensor, useSensor, useSensors, closestCorners
} from '@dnd-kit/core'

export default function DashboardPage() {
  const [activeTask, setActiveTask] = useState<Task | null>(null)

  // 8px activation distance prevents accidental drags on mobile
  const sensors = useSensors(
    useSensor(PointerSensor, {
      activationConstraint: { distance: 8 }
    })
  )

  const handleDragStart = (event: DragStartEvent) => {
    const task = data?.tasks.find(t => t.id === event.active.id)
    if (task) setActiveTask(task)
  }

  const handleDragEnd = async (event: DragEndEvent) => {
    const { active, over } = event
    setActiveTask(null)
    if (!over) return

    const taskId = active.id as string
    const newStatus = over.id as TaskStatus
    const task = data?.tasks.find(t => t.id === taskId)
    if (!task || task.status === newStatus) return

    // Optimistic update — update UI immediately
    setData(prev => {
      if (!prev) return prev
      const updated = prev.tasks.map(t =>
        t.id === taskId ? { ...t, status: newStatus } : t
      )
      return {
        ...prev,
        tasks: updated,
        planned: updated.filter(t => t.status === 'planned').length,
        in_process: updated.filter(t => t.status === 'in_process').length,
        done: updated.filter(t => t.status === 'done').length,
      }
    })

    // Save to backend
    try {
      await api.tasks.update(taskId, { status: newStatus })
    } catch {
      load() // Revert on error
    }
  }

  return (
    <DndContext
      sensors={sensors}
      collisionDetection={closestCorners}
      onDragStart={handleDragStart}
      onDragEnd={handleDragEnd}
    >
      <div className="grid grid-cols-1 md:grid-cols-3 gap-4">
        {COLUMNS.map(col => (
          <TaskColumn key={col.status} {...col} tasks={tasksByStatus(col.status)} />
        ))}
      </div>

      {/* Ghost card shown while dragging */}
      <DragOverlay>
        {activeTask ? (
          <div className="opacity-90 rotate-2 scale-105">
            <TaskCard task={activeTask} />
          </div>
        ) : null}
      </DragOverlay>
    </DndContext>
  )
}
```

### Step 2 — Droppable column
```typescript
import { useDroppable } from '@dnd-kit/core'

export function TaskColumn({ status, label, color, tasks, ... }) {
  const { setNodeRef, isOver } = useDroppable({ id: status })

  return (
    <div className="flex flex-col min-h-[200px]">
      {/* Column header */}
      <div className={`${color} flex items-center justify-between px-3 py-2 rounded-t-xl mb-2`}>
        <span className="font-semibold text-sm">{label}</span>
        <span className="text-xs bg-white bg-opacity-60 px-2 py-0.5 rounded-full">{tasks.length}</span>
      </div>

      {/* Drop zone — highlights when dragging over */}
      <div
        ref={setNodeRef}
        className={`flex flex-col gap-3 flex-1 min-h-[100px] rounded-xl p-1 transition-colors ${
          isOver ? 'bg-indigo-50 border-2 border-dashed border-indigo-300' : ''
        }`}
      >
        {tasks.length === 0 ? (
          <div className={`flex items-center justify-center flex-1 py-8 text-sm border-2 border-dashed rounded-xl ${
            isOver ? 'border-indigo-300 text-indigo-400' : 'border-gray-200 text-gray-300'
          }`}>
            {isOver ? 'Drop here' : 'No tasks'}
          </div>
        ) : (
          tasks.map(task => <TaskCard key={task.id} task={task} ... />)
        )}
      </div>
    </div>
  )
}
```

### Step 3 — Draggable card
```typescript
import { useDraggable } from '@dnd-kit/core'
import { CSS } from '@dnd-kit/utilities'

export function TaskCard({ task, ... }) {
  const { attributes, listeners, setNodeRef, transform, isDragging } = useDraggable({
    id: task.id,
  })

  const style = {
    transform: CSS.Translate.toString(transform),
    opacity: isDragging ? 0.3 : 1,
    cursor: isDragging ? 'grabbing' : 'grab',
  }

  return (
    <div
      ref={setNodeRef}
      style={style}
      {...listeners}
      {...attributes}
      className={`bg-white rounded-xl border p-4 shadow-sm touch-none ${  // touch-none = no scroll conflict
        isDragging ? 'shadow-lg' : ''
      }`}
    >
      {/* card content */}
    </div>
  )
}
```

## Lessons Learned
- **`touch-none` on draggable** — without this, dragging on mobile scrolls the page instead
- **8px activation distance** — prevents accidental drags when tapping on mobile
- **Optimistic updates feel snappy** — update UI immediately, save in background, revert on error
- **`closestCorners` collision** — best for kanban columns. `closestCenter` works better for lists.
- **DragOverlay for ghost card** — the card stays in place (faded) while a copy follows the cursor
- **`over.id` = column status** — make sure `useDroppable({ id: status })` uses the exact status string
- **Don't trigger update if same column** — check `task.status === newStatus` before calling API

## Related Skills
- [rtl-hebrew.md](rtl-hebrew.md)
- [nextjs-on-eks.md](nextjs-on-eks.md)

---
*First used in: CortexNI — May 2026*
*Last updated: May 2026*
