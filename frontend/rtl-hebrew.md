# Skill: RTL + Hebrew Support in Next.js

## What this solves
Auto-detecting Hebrew (or Arabic) text and switching to RTL layout — without requiring users to change any settings.

## When to use
- App used in Israel or Middle East markets
- Users might type in Hebrew or Arabic
- WhatsApp messages might be in Hebrew

## When NOT to use
- English-only app
- Full RTL app (just set `dir="rtl"` globally in layout.tsx)

## Stack / Dependencies
```
next/font/google - Rubik font (supports Hebrew beautifully)
```

## The Pattern

### Step 1 — Hebrew detection hook
```typescript
// hooks/useRTL.ts
export function getTextDirection(text: string): 'rtl' | 'ltr' {
  const hebrewRegex = /[\u0590-\u05FF]/
  const arabicRegex = /[\u0600-\u06FF]/
  if (hebrewRegex.test(text) || arabicRegex.test(text)) return 'rtl'
  return 'ltr'
}

export function useTextDirection(text: string): 'rtl' | 'ltr' {
  return getTextDirection(text)
}
```

### Step 2 — Font with Hebrew support
```typescript
// app/layout.tsx
import { Rubik } from 'next/font/google'

const rubik = Rubik({ 
  subsets: ['latin', 'hebrew'],
  variable: '--font-rubik'
})

export default function RootLayout({ children }) {
  return (
    <html lang="en">
      <body className={rubik.className}>
        {children}
      </body>
    </html>
  )
}
```

### Step 3 — Auto RTL in text display
```typescript
// components/tasks/TaskCard.tsx
import { getTextDirection } from '@/hooks/useRTL'

<h3 
  dir={getTextDirection(task.title)}
  className="font-medium text-gray-900 text-sm"
>
  {task.title}
</h3>

{task.description && (
  <p dir={getTextDirection(task.description)} className="text-gray-500 text-xs">
    {task.description}
  </p>
)}
```

### Step 4 — Auto RTL in textarea (as user types)
```typescript
// app/notes/page.tsx
const [text, setText] = useState('')
const [textDir, setTextDir] = useState<'ltr' | 'rtl'>('ltr')

<textarea
  dir={textDir}
  value={text}
  onChange={e => {
    setText(e.target.value)
    setTextDir(getTextDirection(e.target.value))
  }}
  placeholder="Type in English or Hebrew..."
/>
```

### Step 5 — AI prompt supports Hebrew
```python
# Add to extraction prompt in anthropic_provider.py
EXTRACTION_PROMPT = """Analyze the user's message and extract task information.
The message may be in Hebrew or English — handle both languages.
Extract the task title and description in the SAME language as the input.
...
"""
```

### Step 6 — CSS for RTL support
```css
/* globals.css */
[dir="rtl"] {
  text-align: right;
}

[dir="rtl"] .flex {
  flex-direction: row-reverse;
}
```

## Lessons Learned
- **Rubik is the best font for Hebrew** — supports both Latin and Hebrew, looks great in both
- **Don't set global `dir="rtl"`** — mixed Hebrew/English apps need per-element direction
- **Check first characters only** — most Hebrew texts start with Hebrew, no need to scan full string
- **Tags and labels stay LTR** — only apply RTL to user-generated content (titles, descriptions, notes)
- **Claude handles Hebrew well** — the AI extraction prompt works in Hebrew without special configuration, just mention it in the prompt

## Unicode ranges
```
Hebrew: \u0590-\u05FF
Arabic: \u0600-\u06FF
```

## Related Skills
- [dnd-kit-kanban.md](dnd-kit-kanban.md)

---
*First used in: CortexNI — May 2026*
*Last updated: May 2026*
