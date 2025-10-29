# Data Model: BedBathLimited E-Commerce Platform

**Generated**: October 24, 2025  
**Phase**: 1 - Data Model Design  
**Input**: Feature specification and research decisions

## Core Entities

### Product

Represents all sellable items including mattresses, bedding, pillows, and accessories.

```typescript
interface Product {
  id: string;                    // Unique product identifier
  sku: string;                   // Stock keeping unit
  name: string;                  // Product display name
  description: string;           // Detailed product description
  shortDescription: string;      // Brief summary for listings
  category: ProductCategory;     // Product categorization
  subcategory: string;           // More specific category
  brand: string;                 // Manufacturer/brand name
  
  // Pricing
  basePrice: number;             // Base price in cents
  salePrice?: number;            // Sale price in cents (optional)
  currency: string;              // Currency code (USD)
  
  // Product Variants
  variants: ProductVariant[];    // Available size/color/firmness options
  
  // Media
  images: ProductImage[];        // Product images
  videos?: ProductVideo[];       // Optional product videos
  
  // Specifications
  specifications: Record<string, string>; // Key-value pairs for specs
  features: string[];            // List of key features
  materials: string[];           // Materials used
  certifications: string[];      // Certifications (organic, etc.)
  
  // Inventory
  inventory: InventoryLevel;     // Stock information
  
  // Metadata
  tags: string[];                // Search and filter tags
  seoTitle?: string;             // SEO-optimized title
  seoDescription?: string;       // SEO meta description
  warranty: WarrantyInfo;        // Warranty details
  careInstructions: string;      // Care and maintenance
  
  // Status
  isActive: boolean;             // Product availability
  isNewArrival: boolean;         // New arrival flag
  isFeatured: boolean;           // Featured product flag
  
  // Timestamps
  createdAt: string;             // ISO date string
  updatedAt: string;             // ISO date string
}

enum ProductCategory {
  MATTRESS = 'mattress',
  BEDDING = 'bedding',
  PILLOWS = 'pillows',
  ACCESSORIES = 'accessories'
}

interface ProductVariant {
  id: string;
  name: string;                  // e.g., "Queen - Medium Firm"
  sku: string;                   // Unique SKU for this variant
  attributes: VariantAttribute[]; // Size, firmness, color, etc.
  priceAdjustment: number;       // Price difference from base (in cents)
  inventory: InventoryLevel;     // Variant-specific inventory
  isDefault: boolean;            // Default variant selection
}

interface VariantAttribute {
  name: string;                  // e.g., "Size", "Firmness", "Color"
  value: string;                 // e.g., "Queen", "Medium", "White"
  displayOrder: number;          // Order for UI display
}

interface ProductImage {
  id: string;
  url: string;                   // Image URL
  altText: string;               // Accessibility description
  title?: string;                // Image title
  sortOrder: number;             // Display order
  isMain: boolean;               // Primary product image
  variantIds: string[];          // Which variants this image applies to
}

interface ProductVideo {
  id: string;
  url: string;                   // Video URL
  thumbnailUrl: string;          // Thumbnail image
  title: string;                 // Video title
  duration: number;              // Duration in seconds
  type: 'product_demo' | 'unboxing' | 'review';
}

interface WarrantyInfo {
  duration: number;              // Warranty duration in months
  type: string;                  // Type of warranty
  description: string;           // Warranty details
  claimProcess: string;          // How to claim warranty
}
```

### User Account

Customer profiles for registered users.

```typescript
interface UserAccount {
  id: string;
  email: string;
  firstName: string;
  lastName: string;
  phone?: string;
  
  // Authentication
  passwordHash: string;          // Handled by external auth service
  emailVerified: boolean;
  lastLoginAt?: string;
  
  // Preferences
  preferences: UserPreferences;
  
  // Addresses
  addresses: Address[];
  defaultBillingAddress?: string; // Address ID
  defaultShippingAddress?: string; // Address ID
  
  // Loyalty
  loyaltyStatus: LoyaltyStatus;
  loyaltyPoints: number;
  totalSpent: number;            // Lifetime value in cents
  
  // Marketing
  marketingOptIn: boolean;
  communicationPreferences: CommunicationPreferences;
  
  // Metadata
  createdAt: string;
  updatedAt: string;
  lastActivityAt: string;
}

interface UserPreferences {
  sleepPosition: 'side' | 'back' | 'stomach' | 'combination';
  firmnessPreference: 'soft' | 'medium' | 'firm' | 'extra_firm';
  temperaturePreference: 'cool' | 'neutral' | 'warm';
  materialPreferences: string[]; // Preferred materials
  priceRange: {
    min: number;
    max: number;
  };
}

interface Address {
  id: string;
  type: 'billing' | 'shipping' | 'both';
  firstName: string;
  lastName: string;
  company?: string;
  addressLine1: string;
  addressLine2?: string;
  city: string;
  state: string;
  postalCode: string;
  country: string;
  phone?: string;
  isDefault: boolean;
}

enum LoyaltyStatus {
  BRONZE = 'bronze',
  SILVER = 'silver',
  GOLD = 'gold',
  PLATINUM = 'platinum'
}

interface CommunicationPreferences {
  email: boolean;
  sms: boolean;
  push: boolean;
  orderUpdates: boolean;
  promotions: boolean;
  newsletter: boolean;
}
```

### Order

Purchase transactions and order management.

```typescript
interface Order {
  id: string;
  orderNumber: string;           // Human-readable order number
  customerId?: string;           // Optional for guest orders
  
  // Order Items
  items: OrderItem[];
  
  // Pricing
  subtotal: number;              // Items total in cents
  taxAmount: number;             // Tax amount in cents
  shippingAmount: number;        // Shipping cost in cents
  discountAmount: number;        // Total discounts in cents
  total: number;                 // Final total in cents
  currency: string;
  
  // Addresses
  billingAddress: Address;
  shippingAddress: Address;
  
  // Payment
  paymentMethod: PaymentMethod;
  paymentStatus: PaymentStatus;
  paymentTransactionId?: string;
  
  // Shipping
  shippingMethod: ShippingMethod;
  shippingStatus: ShippingStatus;
  trackingNumber?: string;
  estimatedDeliveryDate?: string;
  actualDeliveryDate?: string;
  
  // Order Status
  status: OrderStatus;
  
  // Discounts
  appliedDiscounts: AppliedDiscount[];
  
  // Special Instructions
  specialInstructions?: string;
  giftMessage?: string;
  
  // Metadata
  createdAt: string;
  updatedAt: string;
  completedAt?: string;
}

interface OrderItem {
  id: string;
  productId: string;
  variantId: string;
  quantity: number;
  unitPrice: number;             // Price per item in cents
  totalPrice: number;            // Line total in cents
  productSnapshot: {            // Product data at time of order
    name: string;
    sku: string;
    image: string;
    specifications: Record<string, string>;
  };
}

enum OrderStatus {
  PENDING = 'pending',
  CONFIRMED = 'confirmed',
  PROCESSING = 'processing',
  SHIPPED = 'shipped',
  DELIVERED = 'delivered',
  CANCELLED = 'cancelled',
  RETURNED = 'returned'
}

enum PaymentStatus {
  PENDING = 'pending',
  AUTHORIZED = 'authorized',
  CAPTURED = 'captured',
  FAILED = 'failed',
  REFUNDED = 'refunded',
  PARTIALLY_REFUNDED = 'partially_refunded'
}

enum ShippingStatus {
  PENDING = 'pending',
  PROCESSING = 'processing',
  SHIPPED = 'shipped',
  IN_TRANSIT = 'in_transit',
  OUT_FOR_DELIVERY = 'out_for_delivery',
  DELIVERED = 'delivered',
  FAILED_DELIVERY = 'failed_delivery'
}

interface PaymentMethod {
  type: 'credit_card' | 'paypal' | 'apple_pay' | 'google_pay' | 'buy_now_pay_later';
  details: Record<string, any>; // Payment-specific details
}

interface ShippingMethod {
  id: string;
  name: string;                 // e.g., "Standard Delivery", "White Glove"
  description: string;
  cost: number;                 // Cost in cents
  estimatedDays: number;        // Delivery time estimate
  isWhiteGlove: boolean;        // Special handling flag
}

interface AppliedDiscount {
  code: string;
  type: 'percentage' | 'fixed_amount' | 'free_shipping';
  value: number;
  description: string;
  discountAmount: number;       // Applied discount in cents
}
```

### Shopping Cart

Temporary storage for products before checkout.

```typescript
interface Cart {
  id: string;
  customerId?: string;           // Optional for guest carts
  sessionId: string;             // Session identifier
  
  items: CartItem[];
  
  // Calculated totals
  subtotal: number;              // Items total in cents
  estimatedTax: number;          // Estimated tax in cents
  estimatedShipping: number;     // Estimated shipping in cents
  estimatedTotal: number;        // Estimated total in cents
  
  // Applied discounts
  appliedDiscounts: AppliedDiscount[];
  
  // Metadata
  createdAt: string;
  updatedAt: string;
  expiresAt: string;             // Cart expiration
}

interface CartItem {
  id: string;
  productId: string;
  variantId: string;
  quantity: number;
  addedAt: string;
  
  // Suggested add-ons
  suggestedAddOns: string[];     // Product IDs for cross-selling
}
```

### Product Review

Customer feedback and ratings.

```typescript
interface ProductReview {
  id: string;
  productId: string;
  customerId: string;
  
  // Review Content
  rating: number;                // 1-5 star rating
  title: string;                 // Review headline
  content: string;               // Review text
  
  // Verification
  isVerifiedPurchase: boolean;
  orderItemId?: string;          // Link to order item if verified
  
  // Helpfulness
  helpfulVotes: number;
  totalVotes: number;
  
  // Moderation
  status: 'pending' | 'approved' | 'rejected';
  moderatorNotes?: string;
  
  // Media
  images: ReviewImage[];
  
  // Metadata
  createdAt: string;
  updatedAt: string;
  publishedAt?: string;
}

interface ReviewImage {
  id: string;
  url: string;
  altText: string;
  sortOrder: number;
}
```

### Inventory Management

Stock levels and availability tracking.

```typescript
interface InventoryLevel {
  productId: string;
  variantId?: string;           // Null for product-level inventory
  
  quantityAvailable: number;
  quantityReserved: number;     // Items in carts but not ordered
  quantityOnOrder: number;      // Items on order from supplier
  
  lowStockThreshold: number;
  isTrackingInventory: boolean;
  
  // Supplier information
  supplierId?: string;
  supplierSku?: string;
  leadTimeDays: number;
  
  // Stock status
  stockStatus: StockStatus;
  
  // Timestamps
  lastUpdated: string;
  lastRestocked?: string;
}

enum StockStatus {
  IN_STOCK = 'in_stock',
  LOW_STOCK = 'low_stock',
  OUT_OF_STOCK = 'out_of_stock',
  BACKORDER = 'backorder',
  DISCONTINUED = 'discontinued'
}
```

### Support Case

Customer service interactions and case management.

```typescript
interface SupportCase {
  id: string;
  caseNumber: string;           // Human-readable case number
  customerId?: string;          // Optional for guest inquiries
  
  // Case Details
  type: SupportCaseType;
  priority: CasePriority;
  status: CaseStatus;
  subject: string;
  description: string;
  
  // Order Reference
  orderId?: string;             // Related order if applicable
  
  // Assignment
  assignedToId?: string;        // Support agent ID
  
  // Communication
  messages: CaseMessage[];
  
  // Resolution
  resolution?: string;
  resolutionDate?: string;
  satisfactionRating?: number;  // 1-5 rating
  
  // Metadata
  createdAt: string;
  updatedAt: string;
  closedAt?: string;
}

enum SupportCaseType {
  GENERAL_INQUIRY = 'general_inquiry',
  ORDER_ISSUE = 'order_issue',
  RETURN_REQUEST = 'return_request',
  WARRANTY_CLAIM = 'warranty_claim',
  PRODUCT_QUESTION = 'product_question',
  TECHNICAL_SUPPORT = 'technical_support'
}

enum CasePriority {
  LOW = 'low',
  MEDIUM = 'medium',
  HIGH = 'high',
  URGENT = 'urgent'
}

enum CaseStatus {
  OPEN = 'open',
  IN_PROGRESS = 'in_progress',
  WAITING_FOR_CUSTOMER = 'waiting_for_customer',
  RESOLVED = 'resolved',
  CLOSED = 'closed'
}

interface CaseMessage {
  id: string;
  senderId: string;             // User or agent ID
  senderType: 'customer' | 'agent' | 'system';
  content: string;
  attachments: MessageAttachment[];
  createdAt: string;
  isInternal: boolean;          // Internal agent notes
}

interface MessageAttachment {
  id: string;
  filename: string;
  url: string;
  fileSize: number;
  mimeType: string;
}
```

### Content Management

Blog articles, FAQs, and educational content.

```typescript
interface Content {
  id: string;
  type: ContentType;
  title: string;
  slug: string;                 // URL-friendly identifier
  excerpt: string;              // Brief summary
  content: string;              // Full content (markdown)
  
  // SEO
  seoTitle?: string;
  seoDescription?: string;
  seoKeywords: string[];
  
  // Categorization
  category: string;
  tags: string[];
  
  // Publishing
  status: ContentStatus;
  publishedAt?: string;
  scheduledAt?: string;
  
  // Authoring
  authorId: string;
  lastEditedById: string;
  
  // Media
  featuredImage?: ContentImage;
  images: ContentImage[];
  
  // Metadata
  createdAt: string;
  updatedAt: string;
  viewCount: number;
}

enum ContentType {
  BLOG_POST = 'blog_post',
  FAQ = 'faq',
  GUIDE = 'guide',
  PRODUCT_EDUCATION = 'product_education'
}

enum ContentStatus {
  DRAFT = 'draft',
  REVIEW = 'review',
  SCHEDULED = 'scheduled',
  PUBLISHED = 'published',
  ARCHIVED = 'archived'
}

interface ContentImage {
  id: string;
  url: string;
  altText: string;
  caption?: string;
  width: number;
  height: number;
}
```

## Data Relationships

### Key Relationships

1. **Product → ProductVariant**: One-to-many relationship for size/color variations
2. **Product → ProductReview**: One-to-many for customer reviews
3. **Product → InventoryLevel**: One-to-many for variant-specific inventory
4. **UserAccount → Order**: One-to-many for customer orders
5. **Order → OrderItem**: One-to-many for order line items
6. **Cart → CartItem**: One-to-many for cart contents
7. **UserAccount → SupportCase**: One-to-many for customer service cases
8. **Order → SupportCase**: Optional one-to-many for order-related cases

### Data Access Patterns

1. **Product Catalog**: Read-heavy operations for browsing and search
2. **User Sessions**: Read/write for authentication and preferences
3. **Shopping Cart**: High read/write frequency for cart operations
4. **Order Processing**: Write-heavy during checkout, read-heavy for tracking
5. **Inventory Updates**: Real-time updates required for stock management
6. **Content Delivery**: Read-heavy for blog and educational content

## Validation Rules

### Product Validation
- SKU must be unique across all products and variants
- Base price must be positive
- At least one variant required for mattresses
- Images must include alt text for accessibility

### Order Validation
- Total must equal subtotal + tax + shipping - discounts
- Billing address required for all orders
- Payment method must be valid and authorized
- Inventory must be available for all order items

### User Account Validation
- Email must be unique and validated
- Password must meet security requirements
- Addresses must include required fields based on country
- Loyalty points cannot be negative

This data model provides a comprehensive foundation for the e-commerce platform while maintaining clear relationships and validation rules for data integrity.