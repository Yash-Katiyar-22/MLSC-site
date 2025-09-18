# Background Paths Component Integration

This project demonstrates the integration of a beautiful animated background paths component using shadcn/ui, Tailwind CSS, and TypeScript.

## Setup Instructions

1. **Install dependencies:**
   ```bash
   npm install
   ```

2. **Run the development server:**
   ```bash
   npm run dev
   ```

3. **Open your browser:**
   Navigate to [http://localhost:3000](http://localhost:3000)

## Project Structure

```
├── app/
│   ├── globals.css          # Global styles with CSS variables
│   ├── layout.tsx           # Root layout component
│   └── page.tsx             # Main page component
├── components/
│   ├── ui/
│   │   ├── button.tsx       # shadcn Button component
│   │   └── background-paths.tsx  # Main BackgroundPaths component
│   └── demo.tsx             # Demo component
├── lib/
│   └── utils.ts             # Utility functions (cn helper)
├── components.json          # shadcn configuration
├── tailwind.config.ts       # Tailwind CSS configuration
└── tsconfig.json           # TypeScript configuration
```

## Component Features

- **Animated SVG Paths**: Smooth floating path animations using Framer Motion
- **Dark Mode Support**: Automatic dark/light theme switching
- **Responsive Design**: Works on all screen sizes
- **TypeScript**: Full type safety
- **Customizable**: Easy to modify title and styling

## Usage

```tsx
import { BackgroundPaths } from "@/components/ui/background-paths"

export function MyComponent() {
  return <BackgroundPaths title="Your Custom Title" />
}
```

## Dependencies

- **Next.js 14**: React framework
- **TypeScript**: Type safety
- **Tailwind CSS**: Utility-first CSS framework
- **Framer Motion**: Animation library
- **shadcn/ui**: Component library
- **Radix UI**: Headless UI components

## Why /components/ui?

The `/components/ui` folder is the standard location for shadcn components because:
- It follows the shadcn CLI conventions
- Separates reusable UI components from business logic components
- Makes it easy to add more shadcn components using `npx shadcn-ui@latest add [component]`
- Maintains consistency with the shadcn ecosystem