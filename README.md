Real-Time Figma Clone

A collaborative design application inspired by Figma, featuring real-time collaboration, interactive canvases, and powerful design tools.

📋 Table of Contents
Introduction
Tech Stack
Features
Quick Start
Code Snippets
Resources
🤖 Introduction

A minimalistic Figma clone that demonstrates real-world collaborative design features, including live cursors, cursor chat, comments, reactions, and canvas drawing using Fabric.js.

Users can collaborate in real time, create and customize designs, upload images, and interact with canvas elements.

⚙️ Tech Stack
Next.js
TypeScript
Liveblocks
Fabric.js
Shadcn UI
Tailwind CSS
🔋 Features
Real-Time Collaboration: Multiple users can work on the same canvas simultaneously.
Multi-Cursors: View other users' cursor positions in real time.
Cursor Chat and Reactions: Communicate and interact directly on the canvas.
Active Users: See who is currently collaborating.
Comment Bubbles: Attach comments to specific canvas elements.
Shape Creation: Create and manipulate different shapes.
Image Uploads: Import images directly onto the canvas.
Customization: Modify the properties and appearance of design elements.
Freeform Drawing: Draw freely on the canvas.
Undo/Redo: Reverse or restore previous actions.
Keyboard Shortcuts: Copy, paste, delete, and trigger various canvas actions.
History: Review previous canvas actions and changes.
Canvas Management: Delete, scale, move, clear, and export canvas elements.
🤸 Quick Start

Follow these steps to run the project locally.

Prerequisites

Make sure you have the following installed:

Git
Node.js
npm
Cloning the Repository
bash
git clone https://github.com/JavaScript-Mastery-Pro/figma-ts.git
cd figma-ts

Installation

Install the project dependencies:

bash
npm install

Environment Variables

Create a .env.local file in the project root and add:

env
NEXT_PUBLIC_LIVEBLOCKS_PUBLIC_KEY=


Add your Liveblocks public API key to enable real-time collaboration.

You can obtain your credentials from Liveblocks.

Running the Project

Start the development server:

bash
npm run dev


Open http://localhost:3000 in your browser.

🕸️ Code Snippets
tailwind.config.ts

<details>
<summary>View configuration</summary>

typescript
import type { Config } from "tailwindcss";

const config = {
  darkMode: ["class"],
  content: [
    "./pages/**/*.{ts,tsx}",
    "./components/**/*.{ts,tsx}",
    "./app/**/*.{ts,tsx}",
    "./src/**/*.{ts,tsx}",
  ],
  prefix: "",
  theme: {
    container: {
      center: true,
      padding: "2rem",
      screens: {
        "2xl": "1400px",
      },
    },
    extend: {
      colors: {
        primary: {
          black: "#14181F",
          green: "#56FFA6",
          grey: {
            100: "#2B303B",
            200: "#202731",
            300: "#C4D3ED",
          },
        },
      },
      keyframes: {
        "accordion-down": {
          from: { height: "0" },
          to: { height: "var(--radix-accordion-content-height)" },
        },
        "accordion-up": {
          from: { height: "var(--radix-accordion-content-height)" },
          to: { height: "0" },
        },
      },
      animation: {
        "accordion-down": "accordion-down 0.2s ease-out",
        "accordion-up": "accordion-up 0.2s ease-out",
      },
    },
  },
  plugins: [require("tailwindcss-animate")],
} satisfies Config;

export default config;


</details>

app/globals.css

<details>
<summary>View styles</summary>

css
@tailwind base;
@tailwind components;
@tailwind utilities;

@import "@liveblocks/react-comments/styles.css";

* {
  font-family:
    work sans,
    sans-serif;
}

@layer utilities {
  .no-ring {
    @apply outline-none ring-0 ring-offset-0 focus:ring-0 focus:ring-offset-0 focus-visible:ring-offset-0 !important;
  }

  .input-ring {
    @apply h-8 rounded-none border-none bg-transparent outline-none ring-offset-0 focus:ring-1 focus:ring-primary-green focus:ring-offset-0 focus-visible:ring-offset-0 !important;
  }

  .right-menu-content {
    @apply flex w-80 flex-col gap-y-1 border-none bg-primary-black py-4 text-white !important;
  }

  .right-menu-item {
    @apply flex justify-between px-3 py-2 hover:bg-primary-grey-200 !important;
  }
}


</details>

🔗 Resources
Project Assets
UI Components
