# Globe to Map Transform

An interactive visualization that smoothly transforms between a 3D globe view and a 2D equirectangular map projection. Built with Next.js, D3.js, and React.

![Globe to Map Transform](https://img.shields.io/badge/Next.js-15.0-black) ![D3.js](https://img.shields.io/badge/D3.js-7.8-orange) ![TypeScript](https://img.shields.io/badge/TypeScript-5.0-blue)

## Features

- **Smooth Animation**: Seamlessly transition between 3D globe and 2D map projections with eased animation
- **Interactive Rotation**: Drag to rotate the globe/map in real-time
- **Drag-to-Rotate**: Click and drag to rotate both globe and map views
- **Geographic Data**: Displays world countries with graticule lines using TopoJSON data
- **Responsive Design**: Adapts to different screen sizes while maintaining aspect ratio
- **Dark Theme**: Modern dark UI with neutral color scheme

## Technologies Used

- **Next.js 15**: React framework with App Router
- **React 18**: UI library
- **D3.js 7.8**: Data visualization and geographic projections
- **TopoJSON**: Geographic data format for efficient world map rendering
- **TypeScript**: Type-safe development
- **Tailwind CSS v4**: Utility-first CSS framework
- **shadcn/ui**: High-quality UI components

## Installation

### Prerequisites

- Node.js 18+ installed on your machine
- npm, yarn, or pnpm package manager

### Setup

1. **Clone or download the project**
   ```bash
   git clone <your-repo-url>
   cd globe-map-transform
   ```

2. **Install dependencies**
   ```bash
   npm install
   # or
   yarn install
   # or
   pnpm install
   ```

3. **Run the development server**
   ```bash
   npm run dev
   # or
   yarn dev
   # or
   pnpm dev
   ```

4. **Open your browser**
   Navigate to [http://localhost:3000](http://localhost:3000)

## Project Structure

```
globe-map-transform/
├── app/
│   ├── globals.css              # Global styles with Tailwind CSS v4
│   ├── layout.tsx               # Root layout component
│   └── page.tsx                 # Main page with demo
├── components/
│   ├── globe-to-map-transform.tsx  # Main visualization component
│   └── ui/
│       └── button.tsx           # Button UI component
├── lib/
│   └── utils.ts                 # Utility functions
├── next.config.mjs              # Next.js configuration
├── package.json                 # Dependencies and scripts
├── tsconfig.json                # TypeScript configuration
└── README.md                    # This file
```

## Usage

### Controls

- **Unroll Globe**: Click to animate from 3D globe to 2D map view
- **Roll to Globe**: Click to animate from 2D map back to 3D globe view
- **Drag**: Click and drag anywhere on the visualization to rotate
- **Reset**: Click to reset rotation to default position

### Customization

#### Change Animation Duration

Edit the `duration` variable in `components/globe-to-map-transform.tsx`:

```typescript
const duration = 2000 // milliseconds
```

#### Adjust Projection Scale

Modify the scale range in the component:

```typescript
const scale = d3.scaleLinear().domain([0, 1]).range([200, 120])
```

#### Change Colors

Update the stroke colors in the component:

```typescript
.attr("stroke", "#cccccc")  // Country borders
.attr("stroke", "#222222")  // Sphere outline
```

## How It Works

The visualization uses D3.js geographic projections to interpolate between two projection types:

1. **Orthographic Projection** (`d3.geoOrthographicRaw`): Creates the 3D globe view
2. **Equirectangular Projection** (`d3.geoEquirectangularRaw`): Creates the 2D map view

The `interpolateProjection` function smoothly transitions between these projections by interpolating the coordinate transformations. The animation progress is controlled by an easing function for smooth visual transitions.

Geographic data is loaded from the [World Atlas TopoJSON](https://github.com/topojson/world-atlas) CDN, which provides optimized country boundaries.

## Development

### Build for Production

```bash
npm run build
npm start
```

### Type Checking

```bash
npx tsc --noEmit
```

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)

## License

This project is open source and available under the [MIT License](LICENSE).

## Credits

- Geographic data: [World Atlas](https://github.com/topojson/world-atlas)
- Visualization library: [D3.js](https://d3js.org/)
- UI components: [shadcn/ui](https://ui.shadcn.com/)
- Framework: [Next.js](https://nextjs.org/)

## Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## Support

If you encounter any issues or have questions, please open an issue on the GitHub repository.
