# Quick Start Guide: BedBathLimited E-Commerce Platform

**Last Updated**: October 24, 2025  
**Target Audience**: Development team members  
**Prerequisites**: Node.js 18+, npm, Git

## Overview

This guide will get you up and running with the BedBathLimited e-commerce platform development environment in under 15 minutes. The platform is built using Next.js with TypeScript and deploys as static files to Azure Static Web Apps.

## Development Environment Setup

### 1. Repository Setup

```bash
# Clone the repository
git clone <repository-url>
cd BedBathLimited

# Install dependencies
npm install

# Copy environment template
cp .env.example .env.local
```

### 2. Environment Configuration

Edit `.env.local` with your local development settings:

```bash
# API Configuration
NEXT_PUBLIC_API_BASE_URL=http://localhost:3001
NEXT_PUBLIC_SITE_URL=http://localhost:3000

# External Services (for development)
NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY=pk_test_...
NEXT_PUBLIC_GOOGLE_ANALYTICS_ID=GA_MEASUREMENT_ID

# Feature Flags
NEXT_PUBLIC_ENABLE_LIVE_CHAT=false
NEXT_PUBLIC_ENABLE_SLEEP_QUIZ=true
NEXT_PUBLIC_ENABLE_PRODUCT_COMPARISON=true

# Development Settings
NODE_ENV=development
NEXT_PUBLIC_DEBUG_MODE=true
```

### 3. Start Development Server

```bash
# Start the development server
npm run dev

# The application will be available at:
# http://localhost:3000
```

## Development Workflow

### Branch Strategy

Follow the SpecKit naming convention:

```bash
# Create new feature branch
git checkout -b 001-ecommerce-platform

# Work on your changes
# ... make changes ...

# Commit and push
git add .
git commit -m "feat: add product catalog component"
git push origin 001-ecommerce-platform

# Create pull request for review
```

### Team Collaboration

**Component Ownership** (to avoid conflicts):

- **Developer 1**: Product catalog, search, comparison
  - `src/components/product/`
  - `src/pages/products/`
  - `src/hooks/useProducts.ts`

- **Developer 2**: Cart, checkout, payments
  - `src/components/cart/`
  - `src/components/checkout/`
  - `src/pages/cart/`
  - `src/hooks/useCart.ts`

- **Developer 3**: User accounts, admin, support
  - `src/components/account/`
  - `src/components/admin/`
  - `src/pages/account/`
  - `src/hooks/useAuth.ts`

**Shared Components**: All developers collaborate on:
- `src/components/common/` (shared UI components)
- `src/lib/` (utilities and configurations)
- `src/services/` (API integration layer)

## Project Structure

```
BedBathLimited/
├── src/
│   ├── components/           # React components
│   │   ├── common/          # Shared UI components
│   │   ├── product/         # Product-specific components
│   │   ├── cart/            # Shopping cart components
│   │   ├── checkout/        # Checkout flow components
│   │   ├── account/         # User account components
│   │   └── admin/           # Admin dashboard components
│   ├── pages/               # Next.js pages (routing)
│   │   ├── products/        # Product pages
│   │   ├── cart/            # Cart and checkout pages
│   │   ├── account/         # User account pages
│   │   └── admin/           # Admin pages
│   ├── hooks/               # Custom React hooks
│   ├── services/            # API integration services
│   ├── lib/                 # Utility functions
│   ├── types/               # TypeScript type definitions
│   └── styles/              # Global styles and Tailwind config
├── public/                  # Static assets
│   ├── images/              # Product images and assets
│   └── data/                # Mock data for development
├── tests/                   # Test files
│   ├── components/          # Component tests
│   ├── pages/               # Page tests
│   └── e2e/                 # End-to-end tests
└── docs/                    # Documentation
```

## Development Commands

```bash
# Development
npm run dev              # Start development server
npm run build            # Build for production
npm run start            # Start production server locally
npm run export           # Export static files

# Code Quality
npm run lint             # Run ESLint
npm run lint:fix         # Fix ESLint issues automatically
npm run format           # Format code with Prettier
npm run type-check       # Run TypeScript type checking

# Testing
npm run test             # Run unit tests
npm run test:watch       # Run tests in watch mode
npm run test:coverage    # Run tests with coverage
npm run test:e2e         # Run Cypress end-to-end tests

# Analysis
npm run analyze          # Analyze bundle size
npm run lighthouse       # Run Lighthouse performance audit
```

## API Integration

### Mock Data for Development

During development, the app uses mock data from `public/data/` directory:

```
public/data/
├── products.json        # Product catalog data
├── categories.json      # Product categories
├── reviews.json         # Customer reviews
└── users.json           # User account data
```

### Service Layer

All API calls go through the service layer in `src/services/`:

```typescript
// Example API service usage
import { productsService } from '@/services/products';

const products = await productsService.getProducts({
  category: 'mattress',
  page: 1,
  limit: 20
});
```

### React Query Integration

API state is managed using React Query:

```typescript
// Example hook usage
import { useProducts } from '@/hooks/useProducts';

function ProductCatalog() {
  const { data: products, isLoading, error } = useProducts({
    category: 'mattress'
  });

  if (isLoading) return <ProductSkeleton />;
  if (error) return <ErrorMessage />;
  
  return <ProductGrid products={products} />;
}
```

## Styling and UI

### Tailwind CSS

The project uses Tailwind CSS for styling. Key conventions:

```tsx
// Component styling example
function ProductCard({ product }: { product: Product }) {
  return (
    <div className="bg-white rounded-lg shadow-md hover:shadow-lg transition-shadow">
      <img 
        src={product.image} 
        alt={product.name}
        className="w-full h-48 object-cover rounded-t-lg"
      />
      <div className="p-4">
        <h3 className="text-lg font-semibold text-gray-900">
          {product.name}
        </h3>
        <p className="text-gray-600 mt-2">{product.shortDescription}</p>
        <div className="mt-4 flex justify-between items-center">
          <span className="text-xl font-bold text-blue-600">
            ${product.price}
          </span>
          <button className="bg-blue-600 text-white px-4 py-2 rounded hover:bg-blue-700">
            Add to Cart
          </button>
        </div>
      </div>
    </div>
  );
}
```

### Design System

Common design tokens are defined in `tailwind.config.js`:

```javascript
// Custom colors, fonts, and spacing
module.exports = {
  theme: {
    extend: {
      colors: {
        brand: {
          primary: '#1e40af',   // Blue-600
          secondary: '#059669', // Emerald-600
          accent: '#dc2626',    // Red-600
        }
      },
      fontFamily: {
        sans: ['Inter', 'system-ui', 'sans-serif'],
      }
    }
  }
}
```

## Testing Strategy

### Unit Tests

Use Jest and React Testing Library for component tests:

```typescript
// Example component test
import { render, screen } from '@testing-library/react';
import { ProductCard } from '@/components/product/ProductCard';

describe('ProductCard', () => {
  it('displays product information correctly', () => {
    const product = {
      id: '1',
      name: 'Memory Foam Mattress',
      price: 899,
      image: '/images/mattress.jpg'
    };

    render(<ProductCard product={product} />);
    
    expect(screen.getByText('Memory Foam Mattress')).toBeInTheDocument();
    expect(screen.getByText('$899')).toBeInTheDocument();
  });
});
```

### E2E Tests

Use Cypress for end-to-end testing:

```typescript
// cypress/e2e/product-catalog.cy.ts
describe('Product Catalog', () => {
  it('allows users to browse and filter products', () => {
    cy.visit('/products');
    cy.get('[data-testid="product-grid"]').should('be.visible');
    
    // Filter by category
    cy.get('[data-testid="category-filter"]').select('mattress');
    cy.get('[data-testid="product-card"]').should('contain', 'Mattress');
    
    // View product details
    cy.get('[data-testid="product-card"]').first().click();
    cy.url().should('include', '/products/');
  });
});
```

## Performance Guidelines

### Code Splitting

Use dynamic imports for heavy components:

```typescript
// Lazy load heavy components
const ProductComparison = dynamic(() => import('@/components/product/ProductComparison'), {
  loading: () => <ComparisonSkeleton />
});
```

### Image Optimization

Use Next.js Image component for optimized images:

```tsx
import Image from 'next/image';

function ProductImage({ product }: { product: Product }) {
  return (
    <Image
      src={product.image}
      alt={product.name}
      width={400}
      height={300}
      sizes="(max-width: 768px) 100vw, (max-width: 1200px) 50vw, 33vw"
      priority={product.isFeatured}
    />
  );
}
```

### Bundle Analysis

Monitor bundle size regularly:

```bash
# Analyze bundle size
npm run analyze

# Check performance
npm run lighthouse
```

## Deployment

### Static Export

The application builds to static files for Azure Static Web Apps:

```bash
# Build and export static files
npm run build
npm run export

# Output will be in the 'out' directory
```

### Environment Variables

Production environment variables are configured in Azure Static Web Apps:

- `NEXT_PUBLIC_API_BASE_URL`: Production API URL
- `NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY`: Production Stripe key
- `NEXT_PUBLIC_GOOGLE_ANALYTICS_ID`: GA4 measurement ID

## Troubleshooting

### Common Issues

1. **Port already in use**:
   ```bash
   # Kill process on port 3000
   npx kill-port 3000
   npm run dev
   ```

2. **Type errors**:
   ```bash
   # Clear TypeScript cache
   rm -rf .next
   npm run type-check
   ```

3. **Dependency issues**:
   ```bash
   # Clear node_modules and reinstall
   rm -rf node_modules package-lock.json
   npm install
   ```

### Getting Help

- **Code Reviews**: Create PR and request review from team
- **Questions**: Use team chat or create GitHub issue
- **Documentation**: Check `/docs` directory for detailed guides

## Next Steps

1. **Run the development server** and explore the application
2. **Review the component library** in Storybook (if available)
3. **Check the project board** for assigned tasks
4. **Set up your development environment** according to your assigned component ownership
5. **Create your first feature branch** and start contributing

Happy coding! 🚀