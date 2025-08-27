# DirectionAwareHover Component

A beautiful React component that creates direction-aware hover effects with smooth animations. Built with TypeScript, Tailwind CSS, and Motion (Framer Motion).

![DirectionAwareHover Demo](https://images.unsplash.com/photo-1663765970236-f2acfde22237?q=80&w=800&auto=format&fit=crop)

## ✨ Features

- 🎯 **Direction Detection**: Automatically detects mouse entry direction (top, bottom, left, right)
- 🎨 **Smooth Animations**: Beautiful transitions powered by Motion/Framer Motion
- 📱 **Responsive Design**: Works seamlessly across different screen sizes
- 🎛️ **Customizable**: Easy to customize with className props
- 🔧 **TypeScript**: Full type safety and IntelliSense support
- 🎨 **Tailwind CSS**: Utility-first styling approach

## 🚀 Demo

The component creates an interactive hover effect where content slides in from the direction your mouse enters the element. Perfect for image galleries, product showcases, or any interactive UI element.

## 📦 Installation

This project uses the following key dependencies:

```bash
npm install motion tailwindcss-animate class-variance-authority clsx tailwind-merge
```

## 🛠️ Tech Stack

- **React 18** - Modern React with hooks
- **TypeScript** - Type safety and better developer experience
- **Tailwind CSS** - Utility-first CSS framework
- **Motion** - Modern animation library (Framer Motion successor)
- **shadcn/ui** - High-quality component system
- **Vite** - Fast build tool and dev server

## 📁 Project Structure

```
src/
├── components/
│   ├── ui/
│   │   └── direction-aware-hover.tsx    # Main component
│   └── direction-aware-hover-demo.tsx   # Demo component
├── lib/
│   └── utils.ts                         # Utility functions
└── hooks/
    └── use-toast.ts                     # Toast hook
```

## 🎯 Usage

### Basic Usage

```tsx
import { DirectionAwareHover } from "@/components/ui/direction-aware-hover";

export default function MyComponent() {
  return (
    <DirectionAwareHover imageUrl="https://example.com/image.jpg">
      <p className="font-bold text-xl">Beautiful Location</p>
      <p className="font-normal text-sm">$299 / night</p>
    </DirectionAwareHover>
  );
}
```

### Advanced Usage with Custom Styling

```tsx
<DirectionAwareHover
  imageUrl="https://example.com/image.jpg"
  className="w-80 h-80 rounded-xl"
  imageClassName="object-cover brightness-75"
  childrenClassName="text-white p-6"
>
  <div>
    <h3 className="text-2xl font-bold mb-2">Custom Content</h3>
    <p className="text-sm opacity-90">Any React content works here</p>
  </div>
</DirectionAwareHover>
```

## 🎨 Props

| Prop | Type | Required | Description |
|------|------|----------|-------------|
| `imageUrl` | `string` | ✅ | URL of the image to display |
| `children` | `React.ReactNode \| string` | ✅ | Content to show on hover |
| `className` | `string` | ❌ | Additional classes for the container |
| `imageClassName` | `string` | ❌ | Additional classes for the image |
| `childrenClassName` | `string` | ❌ | Additional classes for the content overlay |

## 🎭 Animation Details

The component uses sophisticated direction detection:

1. **Mouse Position Calculation**: Determines entry point relative to element center
2. **Direction Mapping**: Maps coordinates to cardinal directions
3. **Smooth Transitions**: Uses Motion for fluid animations
4. **Performance Optimized**: Efficient re-renders and calculations

## 🚀 Getting Started

1. **Clone the repository**
   ```bash
   git clone https://github.com/Jianan-Huang0609/Image_Intro.git
   cd Image_Intro
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Start development server**
   ```bash
   npm run dev
   ```

4. **Open your browser**
   Navigate to `http://localhost:5173`

## 🏗️ Build for Production

```bash
npm run build
```

The built files will be in the `dist` directory.

## 🎨 Customization

### Styling

The component is built with Tailwind CSS and can be easily customized:

```tsx
// Custom dimensions
<DirectionAwareHover 
  className="w-96 h-96 rounded-2xl shadow-2xl"
  // ... other props
/>

// Custom image styling
<DirectionAwareHover 
  imageClassName="object-cover brightness-50 contrast-125"
  // ... other props
/>

// Custom content styling
<DirectionAwareHover 
  childrenClassName="text-center p-8 bg-gradient-to-t from-black/50"
  // ... other props
/>
```

### Animation Variants

You can modify the animation variants in the component file to create different effects:

```tsx
const customVariants = {
  initial: { x: 0, y: 0, opacity: 0 },
  top: { y: 20, opacity: 1 },
  bottom: { y: -20, opacity: 1 },
  left: { x: 20, opacity: 1 },
  right: { x: -20, opacity: 1 },
};
```

## 📋 上传到 GitHub 的步骤：

### 1. 在 GitHub 上创建仓库
1. 访问 [GitHub](https://github.com)
2. 点击右上角的 "+" 按钮，选择 "New repository"
3. 仓库名称设为：`Image_Intro`
4. 添加描述：`A beautiful React component with direction-aware hover effects`
5. 选择 "Public" 
6. **不要**勾选 "Add a README file"（我们已经创建了）
7. 点击 "Create repository"

### 2. 下载项目文件并上传到 GitHub
由于当前环境不支持 Git，请按以下步骤操作：

1. 下载项目的所有文件到本地
2. 在本地环境中初始化 Git 仓库：
   ```bash
   git init
   git add .
   git commit -m "Initial commit: DirectionAwareHover component with demo"
   git remote add origin https://github.com/Jianan-Huang0609/Image_Intro.git
   git branch -M main
   git push -u origin main
   ```

## 📝 README 文件特色：

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

1. Fork the project
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

## 👨‍💻 Author

**Jianan Huang**
- GitHub: [@Jianan-Huang0609](https://github.com/Jianan-Huang0609)

## 🙏 Acknowledgments

- [shadcn/ui](https://ui.shadcn.com/) for the excellent component system
- [Motion](https://motion.dev/) for smooth animations
- [Tailwind CSS](https://tailwindcss.com/) for utility-first styling
- [Unsplash](https://unsplash.com/) for beautiful demo images

---

⭐ If you found this project helpful, please give it a star on GitHub!