# E-Commerce API Service Contract

## 1. Service Overview

### Service Name
**ShopFlow API** - Comprehensive E-Commerce Platform

### Service Description
ShopFlow API is a modern, scalable e-commerce backend service that provides complete product catalog management, shopping cart functionality, and secure payment processing. The service is designed to support web and mobile applications with a RESTful API architecture.

### Business Objectives
- Provide a robust and scalable e-commerce backend for multiple frontend clients
- Enable seamless product browsing, selection, and purchase workflows
- Ensure secure and compliant payment processing
- Support multiple payment methods and currencies
- Deliver high-performance API responses with < 200ms average latency
- Achieve 99.9% uptime SLA

### Target Audience
- E-commerce businesses (B2C and B2B)
- Mobile and web application developers
- Online retailers looking for a headless commerce solution
- Marketplace platforms

### Key Features
- **Product Catalog Management**: Browse, search, filter products with rich metadata
- **Shopping Cart**: Persistent cart with guest and authenticated user support
- **Order Management**: Complete order lifecycle from creation to fulfillment
- **Payment Processing**: Secure payment integration with multiple providers (Stripe, PayPal)
- **User Management**: Authentication, authorization, and profile management
- **Inventory Management**: Real-time stock tracking and updates
- **Promotions & Discounts**: Coupon codes and promotional campaigns
- **Reviews & Ratings**: Product feedback and social proof
- **Search & Recommendations**: Advanced search with AI-powered product recommendations

---

## 2. System Architecture

### High-Level Architecture

```mermaid
graph TB
    subgraph "Client Layer"
        WEB[Web Application]
        MOBILE[Mobile App]
        ADMIN[Admin Dashboard]
    end
    
    subgraph "API Gateway Layer"
        GATEWAY[API Gateway / Load Balancer]
        AUTH[Auth Service]
    end
    
    subgraph "Application Layer"
        CATALOG[Product Catalog Service]
        CART[Shopping Cart Service]
        ORDER[Order Service]
        PAYMENT[Payment Service]
        USER[User Service]
        RECOMMEND[Recommendation Agent]
    end
    
    subgraph "Data Layer"
        POSTGRES[(PostgreSQL)]
        REDIS[(Redis Cache)]
        S3[(S3 Storage)]
        SEARCH[Elasticsearch]
    end
    
    subgraph "External Services"
        STRIPE[Stripe API]
        PAYPAL[PayPal API]
        EMAIL[Email Service]
        ANALYTICS[Analytics]
    end
    
    WEB --> GATEWAY
    MOBILE --> GATEWAY
    ADMIN --> GATEWAY
    
    GATEWAY --> AUTH
    GATEWAY --> CATALOG
    GATEWAY --> CART
    GATEWAY --> ORDER
    GATEWAY --> PAYMENT
    GATEWAY --> USER
    GATEWAY --> RECOMMEND
    
    CATALOG --> POSTGRES
    CATALOG --> REDIS
    CATALOG --> SEARCH
    CART --> REDIS
    CART --> POSTGRES
    ORDER --> POSTGRES
    PAYMENT --> POSTGRES
    USER --> POSTGRES
    
    CATALOG --> S3
    PAYMENT --> STRIPE
    PAYMENT --> PAYPAL
    ORDER --> EMAIL
    
    RECOMMEND --> CATALOG
    RECOMMEND --> ORDER
    RECOMMEND --> ANALYTICS
```

### Component Breakdown

#### Frontend Components
- **Web Application**: React-based SPA for desktop/mobile web
- **Mobile Application**: React Native for iOS/Android
- **Admin Dashboard**: Vue.js-based admin panel for catalog/order management

#### Backend Components
- **API Gateway**: NGINX with rate limiting and request routing
- **Core Services**: Microservices architecture with FastAPI
- **Cache Layer**: Redis for session management and hot data
- **Database**: PostgreSQL for transactional data
- **Search Engine**: Elasticsearch for product search and filtering
- **Message Queue**: RabbitMQ for async processing

#### Agent Component
- **Recommendation Agent**: AI-powered product recommendation engine using collaborative filtering and LLM-based content analysis

### Technology Stack

#### Frontend Stack
- **Framework**: React 18.2+ with TypeScript
- **State Management**: Redux Toolkit + RTK Query
- **UI Library**: Material-UI (MUI) v5
- **Build Tool**: Vite
- **Mobile**: React Native 0.72+

#### Backend Stack
- **Language**: Python 3.11+
- **API Framework**: FastAPI 0.104+
- **ORM**: SQLAlchemy 2.0+
- **Migration**: Alembic
- **Authentication**: JWT with PyJWT
- **Validation**: Pydantic v2
- **Task Queue**: Celery with RabbitMQ
- **Testing**: pytest, pytest-asyncio

#### Database & Storage
- **Primary Database**: PostgreSQL 15+
- **Cache**: Redis 7.0+
- **Search Engine**: Elasticsearch 8.x
- **Object Storage**: AWS S3 or MinIO
- **Message Broker**: RabbitMQ 3.12+

#### Agent Stack
- **Framework**: LangChain 0.1.0+
- **LLM**: OpenAI GPT-4 or Claude
- **Vector DB**: Pinecone or Weaviate
- **ML Framework**: scikit-learn for collaborative filtering

#### Infrastructure
- **Container**: Docker + Docker Compose
- **Orchestration**: Kubernetes (production)
- **CI/CD**: GitHub Actions
- **Monitoring**: Prometheus + Grafana
- **Logging**: ELK Stack (Elasticsearch, Logstash, Kibana)
- **API Documentation**: OpenAPI/Swagger

---

## 3. Frontend Specifications

### UI/UX Requirements

#### Design Principles
- Mobile-first responsive design
- Accessibility (WCAG 2.1 AA compliance)
- Fast page loads (< 2 seconds)
- Intuitive navigation
- Progressive Web App (PWA) capabilities

#### Branding
- Customizable theme system
- Dark mode support
- Multi-language support (i18n)

### Page Structure and Navigation

#### Public Pages
1. **Home Page** (`/`)
   - Hero section with featured products
   - Category navigation
   - Trending products carousel
   - Promotional banners

2. **Product Listing Page** (`/products`, `/category/:slug`)
   - Grid/List view toggle
   - Filters sidebar (price, brand, rating, etc.)
   - Sorting options (price, popularity, rating)
   - Pagination or infinite scroll
   - Breadcrumb navigation

3. **Product Detail Page** (`/product/:id`)
   - Image gallery with zoom
   - Product information (title, price, description)
   - Variant selector (size, color)
   - Add to cart button
   - Reviews and ratings section
   - Related products
   - Stock availability indicator

4. **Search Results** (`/search?q=:query`)
   - Search results grid
   - Filters and sorting
   - Search suggestions

5. **Shopping Cart** (`/cart`)
   - Cart items list with thumbnails
   - Quantity adjustment
   - Remove item functionality
   - Subtotal/Total display
   - Promo code input
   - Proceed to checkout button

6. **Checkout Flow** (`/checkout`)
   - Step 1: Shipping information
   - Step 2: Shipping method selection
   - Step 3: Payment information
   - Step 4: Order review
   - Order confirmation page

#### Authenticated Pages
7. **User Dashboard** (`/account`)
   - Order history
   - Profile settings
   - Saved addresses
   - Payment methods
   - Wishlist

8. **Order Details** (`/account/orders/:id`)
   - Order items
   - Shipping status
   - Tracking information
   - Invoice download

#### Admin Pages
9. **Admin Dashboard** (`/admin`)
   - Sales metrics
   - Recent orders
   - Low stock alerts

10. **Product Management** (`/admin/products`)
    - Product CRUD operations
    - Bulk import/export
    - Image management

11. **Order Management** (`/admin/orders`)
    - Order list with filters
    - Order fulfillment workflow
    - Refund processing

### Component Hierarchy

```
App
├── Layout
│   ├── Header
│   │   ├── Logo
│   │   ├── SearchBar
│   │   ├── Navigation
│   │   ├── CartIcon (with badge)
│   │   └── UserMenu
│   ├── Main
│   │   └── [Page Content]
│   └── Footer
│       ├── FooterLinks
│       └── Newsletter
├── Pages
│   ├── HomePage
│   │   ├── HeroSection
│   │   ├── CategoryGrid
│   │   ├── FeaturedProducts
│   │   └── PromotionalBanner
│   ├── ProductListPage
│   │   ├── FilterSidebar
│   │   ├── ProductGrid
│   │   └── Pagination
│   ├── ProductDetailPage
│   │   ├── ImageGallery
│   │   ├── ProductInfo
│   │   ├── AddToCartSection
│   │   ├── ReviewsSection
│   │   └── RelatedProducts
│   ├── CartPage
│   │   ├── CartItemsList
│   │   ├── CartSummary
│   │   └── PromoCodeInput
│   ├── CheckoutPage
│   │   ├── CheckoutSteps
│   │   ├── ShippingForm
│   │   ├── PaymentForm
│   │   └── OrderSummary
│   └── UserAccountPage
│       ├── AccountSidebar
│       ├── OrderHistory
│       └── ProfileSettings
└── Shared Components
    ├── ProductCard
    ├── Button
    ├── Input
    ├── Modal
    ├── Toast/Notification
    ├── LoadingSpinner
    └── ErrorBoundary
```

### State Management Approach

#### Global State (Redux)
- **User State**: Authentication status, user profile
- **Cart State**: Cart items, quantities, totals
- **UI State**: Modals, notifications, theme

#### Server State (RTK Query)
- **Products**: Cached product data with automatic invalidation
- **Orders**: User order history
- **Categories**: Category tree

#### Local State (React Hooks)
- Form inputs
- UI toggles (dropdowns, accordions)
- Component-specific state

### API Integration Points

```typescript
// API Service Layer
const api = createApi({
  baseQuery: fetchBaseQuery({
    baseUrl: '/api/v1',
    prepareHeaders: (headers, { getState }) => {
      const token = selectAuthToken(getState())
      if (token) {
        headers.set('authorization', `Bearer ${token}`)
      }
      return headers
    },
  }),
  endpoints: (builder) => ({
    // Product endpoints
    getProducts: builder.query<Product[], ProductFilters>(),
    getProduct: builder.query<Product, string>(),
    
    // Cart endpoints
    getCart: builder.query<Cart, void>(),
    addToCart: builder.mutation<Cart, AddToCartRequest>(),
    updateCartItem: builder.mutation<Cart, UpdateCartRequest>(),
    removeFromCart: builder.mutation<Cart, string>(),
    
    // Order endpoints
    createOrder: builder.mutation<Order, CreateOrderRequest>(),
    getOrders: builder.query<Order[], void>(),
    getOrder: builder.query<Order, string>(),
    
    // User endpoints
    login: builder.mutation<AuthResponse, LoginRequest>(),
    register: builder.mutation<AuthResponse, RegisterRequest>(),
    getProfile: builder.query<User, void>(),
  }),
})
```

---

## 4. Backend Specifications

### API Architecture

#### Design Principles
- RESTful API design
- Stateless authentication (JWT)
- API versioning (v1, v2)
- HATEOAS principles
- Clear error responses
- Rate limiting

#### Base URL Structure
```
Production: https://api.shopflow.com/v1
Staging: https://api-staging.shopflow.com/v1
Development: http://localhost:8000/v1
```

### Service Structure

```
shopflow-api/
├── app/
│   ├── __init__.py
│   ├── main.py                 # FastAPI application
│   ├── config.py               # Configuration management
│   ├── dependencies.py         # Dependency injection
│   ├── middleware/
│   │   ├── auth.py            # JWT authentication
│   │   ├── cors.py            # CORS configuration
│   │   └── rate_limit.py      # Rate limiting
│   ├── api/
│   │   └── v1/
│   │       ├── __init__.py
│   │       ├── router.py      # Main router
│   │       ├── products.py    # Product endpoints
│   │       ├── cart.py        # Cart endpoints
│   │       ├── orders.py      # Order endpoints
│   │       ├── users.py       # User endpoints
│   │       ├── auth.py        # Authentication endpoints
│   │       ├── payments.py    # Payment endpoints
│   │       └── reviews.py     # Review endpoints
│   ├── models/                # SQLAlchemy models
│   │   ├── __init__.py
│   │   ├── user.py
│   │   ├── product.py
│   │   ├── cart.py
│   │   ├── order.py
│   │   ├── payment.py
│   │   └── review.py
│   ├── schemas/               # Pydantic schemas
│   │   ├── __init__.py
│   │   ├── user.py
│   │   ├── product.py
│   │   ├── cart.py
│   │   ├── order.py
│   │   └── payment.py
│   ├── services/              # Business logic
│   │   ├── product_service.py
│   │   ├── cart_service.py
│   │   ├── order_service.py
│   │   ├── payment_service.py
│   │   └── user_service.py
│   ├── repositories/          # Data access layer
│   │   ├── product_repository.py
│   │   ├── cart_repository.py
│   │   ├── order_repository.py
│   │   └── user_repository.py
│   ├── core/
│   │   ├── security.py        # Password hashing, JWT
│   │   ├── cache.py           # Redis utilities
│   │   ├── database.py        # DB connection
│   │   └── exceptions.py      # Custom exceptions
│   └── tasks/                 # Celery tasks
│       ├── email.py
│       ├── inventory.py
│       └── analytics.py
├── tests/
│   ├── conftest.py
│   ├── test_products.py
│   ├── test_cart.py
│   ├── test_orders.py
│   └── test_auth.py
├── alembic/                   # Database migrations
├── requirements.txt
├── docker-compose.yml
└── README.md
```

### Authentication & Authorization

#### JWT Token Structure
```json
{
  "sub": "user_id",
  "email": "user@example.com",
  "role": "customer|admin",
  "exp": 1234567890,
  "iat": 1234567890
}
```

#### Authorization Levels
- **Public**: No authentication required (browse products)
- **Customer**: Authenticated user (manage cart, orders)
- **Admin**: Administrative access (manage catalog, view all orders)
- **System**: Internal service-to-service calls

#### Security Measures
- Password hashing with bcrypt (cost factor: 12)
- JWT with RS256 algorithm
- Token expiration: 24 hours (access), 30 days (refresh)
- Rate limiting: 100 requests/minute per IP
- HTTPS only in production
- SQL injection prevention via ORM
- XSS protection with content security policy

### Business Logic Requirements

#### Product Catalog Service
- CRUD operations for products
- Product search with fuzzy matching
- Advanced filtering (price range, category, brand, ratings)
- Product variant management (size, color, etc.)
- Image upload and management
- Stock level tracking
- Low stock alerts

#### Shopping Cart Service
- Guest cart (session-based)
- Persistent cart for authenticated users
- Cart merging on login
- Real-time price updates
- Stock validation before checkout
- Cart expiration (30 days for authenticated, 7 days for guest)
- Apply discount codes

#### Order Service
- Order creation from cart
- Order status management (pending → confirmed → shipped → delivered)
- Order cancellation (within 1 hour of placement)
- Refund processing
- Order history and tracking
- Invoice generation
- Email notifications at each status change

#### Payment Service
- Multiple payment provider support (Stripe, PayPal)
- Payment intent creation
- Payment confirmation handling
- Webhook processing for async payments
- Payment retry logic
- Refund processing
- PCI compliance requirements

#### User Service
- User registration with email verification
- Login with password
- Password reset flow
- Profile management
- Address book management
- Payment method management
- Order history access

---

## 5. Agent Specifications

### Agent Purpose
**ShopFlow Recommendation Agent** - An AI-powered agent that provides personalized product recommendations, answers customer queries, and assists with product discovery.

### Capabilities

#### 1. Product Recommendations
- **Collaborative Filtering**: Recommend based on similar user behavior
- **Content-Based**: Recommend similar products based on attributes
- **Hybrid Approach**: Combine both methods for better accuracy
- **Context-Aware**: Consider user's current cart, browsing history, and session

#### 2. Natural Language Product Search
- Understand complex queries: "blue running shoes under $100"
- Extract filters from natural language
- Handle synonyms and variations
- Provide search refinement suggestions

#### 3. Customer Support
- Answer product-related questions
- Provide sizing guidance
- Explain shipping policies
- Help with order tracking

#### 4. Conversational Shopping
- Interactive product discovery
- Compare multiple products
- Explain product features
- Suggest alternatives

### Integration Points

```mermaid
graph LR
    USER[User] --> AGENT[Recommendation Agent]
    AGENT --> CATALOG[Product Catalog Service]
    AGENT --> ORDER[Order Service]
    AGENT --> VECTOR[Vector DB]
    AGENT --> LLM[LLM API]
    AGENT --> ANALYTICS[Analytics Service]
    
    CATALOG --> AGENT
    ORDER --> AGENT
    VECTOR --> AGENT
```

### Tools and APIs

#### Agent Tools
1. **Product Search Tool**
   - Function: Search products by text query
   - Input: Search query string
   - Output: List of matching products

2. **Get Product Details Tool**
   - Function: Fetch detailed product information
   - Input: Product ID
   - Output: Complete product data

3. **Get Recommendations Tool**
   - Function: Generate personalized recommendations
   - Input: User ID, context (current product, cart items)
   - Output: List of recommended products

4. **Get Similar Products Tool**
   - Function: Find similar products
   - Input: Product ID
   - Output: Similar products list

5. **User Order History Tool**
   - Function: Retrieve user's past orders
   - Input: User ID
   - Output: Order history with product details

6. **Apply Filters Tool**
   - Function: Filter products by criteria
   - Input: Filter parameters (price range, category, brand)
   - Output: Filtered product list

### Conversation Flow Design

#### Welcome Flow
```
Agent: Hi! I'm your shopping assistant. How can I help you today?
User: I'm looking for running shoes
Agent: [Uses Product Search Tool] 
       Great! I found 45 running shoes. To help narrow it down:
       - What's your budget range?
       - Any preferred brands?
       - What surface will you be running on (road, trail)?
```

#### Recommendation Flow
```
User: [Viewing Product X]
Agent: [Analyzes product, uses Get Similar Products]
       Based on this product, you might also like:
       1. [Product Y] - Similar style, higher rated
       2. [Product Z] - Same brand, different color
       Would you like to see more details on any of these?
```

#### Support Flow
```
User: Will this fit me if I wear size 10?
Agent: [Accesses product sizing information]
       This product runs true to size. Based on reviews, size 10 customers
       recommend ordering your normal size. Would you like to see the size chart?
```

### Agent Implementation

```python
from langchain.agents import AgentExecutor, create_openai_functions_agent
from langchain.tools import Tool
from langchain_openai import ChatOpenAI

# Define tools
product_search_tool = Tool(
    name="product_search",
    description="Search for products by text query",
    func=product_service.search_products
)

get_product_tool = Tool(
    name="get_product",
    description="Get detailed information about a specific product",
    func=product_service.get_product_by_id
)

recommendations_tool = Tool(
    name="get_recommendations",
    description="Get personalized product recommendations for a user",
    func=recommendation_service.get_recommendations
)

# Create agent
llm = ChatOpenAI(model="gpt-4", temperature=0.7)
tools = [product_search_tool, get_product_tool, recommendations_tool]

agent = create_openai_functions_agent(llm, tools, system_prompt)
agent_executor = AgentExecutor(agent=agent, tools=tools)
```

---

## 6. Data Models

### Entity-Relationship Diagram

```mermaid
erDiagram
    USER ||--o{ ORDER : places
    USER ||--o{ CART : has
    USER ||--o{ REVIEW : writes
    USER ||--o{ ADDRESS : has
    
    PRODUCT ||--o{ CART_ITEM : contains
    PRODUCT ||--o{ ORDER_ITEM : contains
    PRODUCT ||--o{ REVIEW : receives
    PRODUCT }o--|| CATEGORY : belongs_to
    PRODUCT ||--o{ PRODUCT_IMAGE : has
    PRODUCT ||--o{ PRODUCT_VARIANT : has
    
    CART ||--o{ CART_ITEM : contains
    
    ORDER ||--o{ ORDER_ITEM : contains
    ORDER ||--|| PAYMENT : has
    ORDER ||--|| ADDRESS : ships_to
    
    CATEGORY ||--o{ CATEGORY : parent_of
```

### Database Schema

#### User Table
```sql
CREATE TABLE users (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    email VARCHAR(255) UNIQUE NOT NULL,
    password_hash VARCHAR(255) NOT NULL,
    first_name VARCHAR(100),
    last_name VARCHAR(100),
    phone VARCHAR(20),
    role VARCHAR(20) DEFAULT 'customer', -- customer, admin
    email_verified BOOLEAN DEFAULT FALSE,
    is_active BOOLEAN DEFAULT TRUE,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    last_login_at TIMESTAMP,
    
    CONSTRAINT email_format CHECK (email ~* '^[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\.[A-Z|a-z]{2,}$')
);

CREATE INDEX idx_users_email ON users(email);
CREATE INDEX idx_users_created_at ON users(created_at);
```

#### Product Table
```sql
CREATE TABLE products (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    sku VARCHAR(100) UNIQUE NOT NULL,
    name VARCHAR(255) NOT NULL,
    slug VARCHAR(255) UNIQUE NOT NULL,
    description TEXT,
    short_description VARCHAR(500),
    price DECIMAL(10, 2) NOT NULL,
    compare_at_price DECIMAL(10, 2), -- Original price for discount display
    cost DECIMAL(10, 2), -- Cost price (admin only)
    category_id UUID REFERENCES categories(id),
    brand VARCHAR(100),
    weight DECIMAL(8, 2), -- in kg
    dimensions JSONB, -- {length, width, height}
    stock_quantity INTEGER DEFAULT 0,
    low_stock_threshold INTEGER DEFAULT 10,
    is_active BOOLEAN DEFAULT TRUE,
    is_featured BOOLEAN DEFAULT FALSE,
    tags TEXT[], -- Array of tags
    metadata JSONB, -- Flexible attributes
    seo_title VARCHAR(255),
    seo_description TEXT,
    average_rating DECIMAL(3, 2) DEFAULT 0.0,
    review_count INTEGER DEFAULT 0,
    sales_count INTEGER DEFAULT 0,
    view_count INTEGER DEFAULT 0,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    
    CONSTRAINT positive_price CHECK (price >= 0),
    CONSTRAINT positive_stock CHECK (stock_quantity >= 0),
    CONSTRAINT valid_rating CHECK (average_rating >= 0 AND average_rating <= 5)
);

CREATE INDEX idx_products_category ON products(category_id);
CREATE INDEX idx_products_slug ON products(slug);
CREATE INDEX idx_products_sku ON products(sku);
CREATE INDEX idx_products_is_active ON products(is_active);
CREATE INDEX idx_products_price ON products(price);
CREATE INDEX idx_products_created_at ON products(created_at DESC);
CREATE INDEX idx_products_tags ON products USING GIN(tags);
```

#### Category Table
```sql
CREATE TABLE categories (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name VARCHAR(100) NOT NULL,
    slug VARCHAR(100) UNIQUE NOT NULL,
    description TEXT,
    parent_id UUID REFERENCES categories(id),
    level INTEGER DEFAULT 0,
    path VARCHAR(500), -- Materialized path: /electronics/computers/laptops
    image_url VARCHAR(500),
    is_active BOOLEAN DEFAULT TRUE,
    sort_order INTEGER DEFAULT 0,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_categories_parent ON categories(parent_id);
CREATE INDEX idx_categories_slug ON categories(slug);
CREATE INDEX idx_categories_path ON categories(path);
```

#### Cart Table
```sql
CREATE TABLE carts (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID REFERENCES users(id) ON DELETE CASCADE,
    session_id VARCHAR(255), -- For guest carts
    status VARCHAR(20) DEFAULT 'active', -- active, abandoned, converted
    subtotal DECIMAL(10, 2) DEFAULT 0.0,
    discount_amount DECIMAL(10, 2) DEFAULT 0.0,
    tax_amount DECIMAL(10, 2) DEFAULT 0.0,
    total DECIMAL(10, 2) DEFAULT 0.0,
    coupon_code VARCHAR(50),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    expires_at TIMESTAMP,
    
    CONSTRAINT user_or_session CHECK (user_id IS NOT NULL OR session_id IS NOT NULL)
);

CREATE INDEX idx_carts_user ON carts(user_id);
CREATE INDEX idx_carts_session ON carts(session_id);
CREATE INDEX idx_carts_status ON carts(status);
```

#### Cart Item Table
```sql
CREATE TABLE cart_items (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    cart_id UUID REFERENCES carts(id) ON DELETE CASCADE,
    product_id UUID REFERENCES products(id) ON DELETE CASCADE,
    variant_id UUID REFERENCES product_variants(id),
    quantity INTEGER NOT NULL DEFAULT 1,
    price DECIMAL(10, 2) NOT NULL, -- Price at time of adding
    subtotal DECIMAL(10, 2) NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    
    CONSTRAINT positive_quantity CHECK (quantity > 0),
    UNIQUE(cart_id, product_id, variant_id)
);

CREATE INDEX idx_cart_items_cart ON cart_items(cart_id);
CREATE INDEX idx_cart_items_product ON cart_items(product_id);
```

#### Order Table
```sql
CREATE TABLE orders (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    order_number VARCHAR(50) UNIQUE NOT NULL,
    user_id UUID REFERENCES users(id),
    status VARCHAR(50) DEFAULT 'pending', -- pending, confirmed, processing, shipped, delivered, cancelled, refunded
    payment_status VARCHAR(50) DEFAULT 'pending', -- pending, paid, failed, refunded
    subtotal DECIMAL(10, 2) NOT NULL,
    discount_amount DECIMAL(10, 2) DEFAULT 0.0,
    tax_amount DECIMAL(10, 2) DEFAULT 0.0,
    shipping_amount DECIMAL(10, 2) DEFAULT 0.0,
    total DECIMAL(10, 2) NOT NULL,
    currency VARCHAR(3) DEFAULT 'USD',
    
    -- Customer info
    customer_email VARCHAR(255) NOT NULL,
    customer_phone VARCHAR(20),
    
    -- Shipping address
    shipping_address_id UUID REFERENCES addresses(id),
    
    -- Billing address
    billing_address_id UUID REFERENCES addresses(id),
    
    -- Shipping
    shipping_method VARCHAR(100),
    tracking_number VARCHAR(100),
    tracking_url VARCHAR(500),
    
    -- Metadata
    notes TEXT,
    admin_notes TEXT,
    coupon_code VARCHAR(50),
    ip_address INET,
    user_agent TEXT,
    
    -- Timestamps
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    confirmed_at TIMESTAMP,
    shipped_at TIMESTAMP,
    delivered_at TIMESTAMP,
    cancelled_at TIMESTAMP,
    
    CONSTRAINT positive_total CHECK (total >= 0)
);

CREATE INDEX idx_orders_user ON orders(user_id);
CREATE INDEX idx_orders_number ON orders(order_number);
CREATE INDEX idx_orders_status ON orders(status);
CREATE INDEX idx_orders_created_at ON orders(created_at DESC);
CREATE INDEX idx_orders_email ON orders(customer_email);
```

#### Order Item Table
```sql
CREATE TABLE order_items (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    order_id UUID REFERENCES orders(id) ON DELETE CASCADE,
    product_id UUID REFERENCES products(id),
    variant_id UUID REFERENCES product_variants(id),
    
    -- Snapshot product data at time of order
    product_name VARCHAR(255) NOT NULL,
    product_sku VARCHAR(100),
    variant_name VARCHAR(255),
    
    quantity INTEGER NOT NULL,
    price DECIMAL(10, 2) NOT NULL,
    subtotal DECIMAL(10, 2) NOT NULL,
    tax_amount DECIMAL(10, 2) DEFAULT 0.0,
    discount_amount DECIMAL(10, 2) DEFAULT 0.0,
    total DECIMAL(10, 2) NOT NULL,
    
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    
    CONSTRAINT positive_quantity CHECK (quantity > 0)
);

CREATE INDEX idx_order_items_order ON order_items(order_id);
CREATE INDEX idx_order_items_product ON order_items(product_id);
```

#### Payment Table
```sql
CREATE TABLE payments (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    order_id UUID REFERENCES orders(id) ON DELETE CASCADE,
    payment_method VARCHAR(50) NOT NULL, -- stripe, paypal, credit_card
    payment_provider VARCHAR(50) NOT NULL,
    provider_payment_id VARCHAR(255), -- External payment ID
    
    amount DECIMAL(10, 2) NOT NULL,
    currency VARCHAR(3) DEFAULT 'USD',
    status VARCHAR(50) DEFAULT 'pending', -- pending, processing, succeeded, failed, refunded
    
    -- Card info (last 4 digits only)
    card_last4 VARCHAR(4),
    card_brand VARCHAR(20),
    
    -- Payment metadata
    metadata JSONB,
    error_message TEXT,
    
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    succeeded_at TIMESTAMP,
    failed_at TIMESTAMP
);

CREATE INDEX idx_payments_order ON payments(order_id);
CREATE INDEX idx_payments_provider_id ON payments(provider_payment_id);
CREATE INDEX idx_payments_status ON payments(status);
```

#### Address Table
```sql
CREATE TABLE addresses (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID REFERENCES users(id) ON DELETE CASCADE,
    
    first_name VARCHAR(100),
    last_name VARCHAR(100),
    company VARCHAR(100),
    address_line1 VARCHAR(255) NOT NULL,
    address_line2 VARCHAR(255),
    city VARCHAR(100) NOT NULL,
    state VARCHAR(100),
    postal_code VARCHAR(20) NOT NULL,
    country VARCHAR(2) NOT NULL, -- ISO 3166-1 alpha-2
    phone VARCHAR(20),
    
    is_default_shipping BOOLEAN DEFAULT FALSE,
    is_default_billing BOOLEAN DEFAULT FALSE,
    
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_addresses_user ON addresses(user_id);
```

#### Review Table
```sql
CREATE TABLE reviews (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    product_id UUID REFERENCES products(id) ON DELETE CASCADE,
    user_id UUID REFERENCES users(id) ON DELETE SET NULL,
    order_id UUID REFERENCES orders(id),
    
    rating INTEGER NOT NULL,
    title VARCHAR(255),
    comment TEXT,
    
    is_verified_purchase BOOLEAN DEFAULT FALSE,
    is_approved BOOLEAN DEFAULT FALSE,
    
    helpful_count INTEGER DEFAULT 0,
    
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    
    CONSTRAINT valid_rating CHECK (rating >= 1 AND rating <= 5),
    UNIQUE(product_id, user_id, order_id)
);

CREATE INDEX idx_reviews_product ON reviews(product_id);
CREATE INDEX idx_reviews_user ON reviews(user_id);
CREATE INDEX idx_reviews_rating ON reviews(rating);
CREATE INDEX idx_reviews_created_at ON reviews(created_at DESC);
```

#### Product Variant Table
```sql
CREATE TABLE product_variants (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    product_id UUID REFERENCES products(id) ON DELETE CASCADE,
    sku VARCHAR(100) UNIQUE NOT NULL,
    name VARCHAR(255), -- e.g., "Large / Red"
    
    -- Variant attributes
    attributes JSONB, -- {size: "L", color: "Red"}
    
    price DECIMAL(10, 2),
    compare_at_price DECIMAL(10, 2),
    cost DECIMAL(10, 2),
    
    stock_quantity INTEGER DEFAULT 0,
    weight DECIMAL(8, 2),
    
    is_active BOOLEAN DEFAULT TRUE,
    sort_order INTEGER DEFAULT 0,
    
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_variants_product ON product_variants(product_id);
CREATE INDEX idx_variants_sku ON product_variants(sku);
```

#### Product Image Table
```sql
CREATE TABLE product_images (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    product_id UUID REFERENCES products(id) ON DELETE CASCADE,
    variant_id UUID REFERENCES product_variants(id) ON DELETE SET NULL,
    
    url VARCHAR(500) NOT NULL,
    alt_text VARCHAR(255),
    sort_order INTEGER DEFAULT 0,
    is_primary BOOLEAN DEFAULT FALSE,
    
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_product_images_product ON product_images(product_id);
CREATE INDEX idx_product_images_variant ON product_images(variant_id);
```

### Pydantic Schemas

#### Product Schemas
```python
from pydantic import BaseModel, Field, validator
from typing import Optional, List
from datetime import datetime
from decimal import Decimal

class ProductBase(BaseModel):
    name: str = Field(..., min_length=1, max_length=255)
    slug: str = Field(..., min_length=1, max_length=255)
    description: Optional[str] = None
    short_description: Optional[str] = Field(None, max_length=500)
    price: Decimal = Field(..., ge=0, decimal_places=2)
    compare_at_price: Optional[Decimal] = Field(None, ge=0, decimal_places=2)
    category_id: Optional[str] = None
    brand: Optional[str] = Field(None, max_length=100)
    stock_quantity: int = Field(0, ge=0)
    tags: List[str] = []
    is_active: bool = True
    is_featured: bool = False

class ProductCreate(ProductBase):
    sku: str = Field(..., min_length=1, max_length=100)

class ProductUpdate(BaseModel):
    name: Optional[str] = Field(None, min_length=1, max_length=255)
    description: Optional[str] = None
    price: Optional[Decimal] = Field(None, ge=0)
    stock_quantity: Optional[int] = Field(None, ge=0)
    is_active: Optional[bool] = None

class ProductResponse(ProductBase):
    id: str
    sku: str
    average_rating: Decimal
    review_count: int
    sales_count: int
    created_at: datetime
    updated_at: datetime
    
    class Config:
        from_attributes = True

class ProductListResponse(BaseModel):
    products: List[ProductResponse]
    total: int
    page: int
    page_size: int
    total_pages: int
```

#### Cart Schemas
```python
class CartItemBase(BaseModel):
    product_id: str
    variant_id: Optional[str] = None
    quantity: int = Field(..., ge=1)

class CartItemCreate(CartItemBase):
    pass

class CartItemUpdate(BaseModel):
    quantity: int = Field(..., ge=1)

class CartItemResponse(CartItemBase):
    id: str
    price: Decimal
    subtotal: Decimal
    product_name: str
    product_image: Optional[str]
    created_at: datetime

class CartResponse(BaseModel):
    id: str
    items: List[CartItemResponse]
    subtotal: Decimal
    discount_amount: Decimal
    tax_amount: Decimal
    total: Decimal
    coupon_code: Optional[str]
    item_count: int
    created_at: datetime
    updated_at: datetime
```

#### Order Schemas
```python
class OrderItemResponse(BaseModel):
    id: str
    product_id: str
    product_name: str
    product_sku: str
    variant_name: Optional[str]
    quantity: int
    price: Decimal
    subtotal: Decimal
    total: Decimal

class AddressSchema(BaseModel):
    first_name: str
    last_name: str
    address_line1: str
    address_line2: Optional[str]
    city: str
    state: str
    postal_code: str
    country: str
    phone: str

class OrderCreate(BaseModel):
    shipping_address: AddressSchema
    billing_address: AddressSchema
    shipping_method: str
    payment_method: str
    notes: Optional[str]

class OrderResponse(BaseModel):
    id: str
    order_number: str
    status: str
    payment_status: str
    items: List[OrderItemResponse]
    subtotal: Decimal
    discount_amount: Decimal
    tax_amount: Decimal
    shipping_amount: Decimal
    total: Decimal
    currency: str
    customer_email: str
    shipping_address: AddressSchema
    tracking_number: Optional[str]
    created_at: datetime
    updated_at: datetime
```

---

## 7. API Specifications

### Authentication Endpoints

#### POST /v1/auth/register
Register a new user account.

**Request:**
```json
{
  "email": "user@example.com",
  "password": "SecurePass123!",
  "first_name": "John",
  "last_name": "Doe",
  "phone": "+1234567890"
}
```

**Response:** `201 Created`
```json
{
  "access_token": "eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXVCJ9...",
  "refresh_token": "eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXVCJ9...",
  "token_type": "Bearer",
  "expires_in": 86400,
  "user": {
    "id": "550e8400-e29b-41d4-a716-446655440000",
    "email": "user@example.com",
    "first_name": "John",
    "last_name": "Doe",
    "role": "customer"
  }
}
```

**Errors:**
- `400 Bad Request`: Validation error
- `409 Conflict`: Email already exists

---

#### POST /v1/auth/login
Authenticate user and receive JWT token.

**Request:**
```json
{
  "email": "user@example.com",
  "password": "SecurePass123!"
}
```

**Response:** `200 OK`
```json
{
  "access_token": "eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXVCJ9...",
  "refresh_token": "eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXVCJ9...",
  "token_type": "Bearer",
  "expires_in": 86400
}
```

**Errors:**
- `401 Unauthorized`: Invalid credentials
- `403 Forbidden`: Account not verified or inactive

---

#### POST /v1/auth/refresh
Refresh access token using refresh token.

**Request:**
```json
{
  "refresh_token": "eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXVCJ9..."
}
```

**Response:** `200 OK`
```json
{
  "access_token": "eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXVCJ9...",
  "token_type": "Bearer",
  "expires_in": 86400
}
```

---

### Product Endpoints

#### GET /v1/products
List products with filtering, sorting, and pagination.

**Query Parameters:**
- `page` (integer, default: 1): Page number
- `page_size` (integer, default: 20, max: 100): Items per page
- `category` (string): Filter by category slug
- `min_price` (decimal): Minimum price filter
- `max_price` (decimal): Maximum price filter
- `brand` (string): Filter by brand
- `tags` (string): Comma-separated tags
- `search` (string): Search query
- `sort` (string): Sort by (`price_asc`, `price_desc`, `created_desc`, `rating_desc`, `popular`)
- `is_featured` (boolean): Filter featured products

**Response:** `200 OK`
```json
{
  "products": [
    {
      "id": "550e8400-e29b-41d4-a716-446655440000",
      "sku": "SHOE-RUN-001",
      "name": "Ultra Boost Running Shoes",
      "slug": "ultra-boost-running-shoes",
      "short_description": "Comfortable running shoes with boost technology",
      "price": 129.99,
      "compare_at_price": 159.99,
      "category_id": "cat-123",
      "brand": "Adidas",
      "stock_quantity": 45,
      "average_rating": 4.5,
      "review_count": 128,
      "is_featured": true,
      "tags": ["running", "sports", "footwear"],
      "images": [
        {
          "url": "https://cdn.shopflow.com/products/shoe-001-1.jpg",
          "alt_text": "Front view",
          "is_primary": true
        }
      ],
      "created_at": "2025-01-15T10:30:00Z"
    }
  ],
  "total": 150,
  "page": 1,
  "page_size": 20,
  "total_pages": 8
}
```

---

#### GET /v1/products/{product_id}
Get detailed product information.

**Response:** `200 OK`
```json
{
  "id": "550e8400-e29b-41d4-a716-446655440000",
  "sku": "SHOE-RUN-001",
  "name": "Ultra Boost Running Shoes",
  "slug": "ultra-boost-running-shoes",
  "description": "Experience ultimate comfort with our Ultra Boost technology...",
  "short_description": "Comfortable running shoes with boost technology",
  "price": 129.99,
  "compare_at_price": 159.99,
  "category": {
    "id": "cat-123",
    "name": "Running Shoes",
    "slug": "running-shoes"
  },
  "brand": "Adidas",
  "stock_quantity": 45,
  "average_rating": 4.5,
  "review_count": 128,
  "sales_count": 543,
  "is_featured": true,
  "tags": ["running", "sports", "footwear"],
  "variants": [
    {
      "id": "var-001",
      "sku": "SHOE-RUN-001-L-BLK",
      "name": "Large / Black",
      "attributes": {
        "size": "L",
        "color": "Black"
      },
      "price": 129.99,
      "stock_quantity": 15
    }
  ],
  "images": [
    {
      "id": "img-001",
      "url": "https://cdn.shopflow.com/products/shoe-001-1.jpg",
      "alt_text": "Front view",
      "is_primary": true,
      "sort_order": 0
    }
  ],
  "related_products": ["prod-002", "prod-003"],
  "created_at": "2025-01-15T10:30:00Z",
  "updated_at": "2025-10-17T14:22:00Z"
}
```

**Errors:**
- `404 Not Found`: Product not found

---

#### POST /v1/products
Create a new product (Admin only).

**Authentication:** Required (Admin role)

**Request:**
```json
{
  "sku": "SHOE-RUN-002",
  "name": "Air Max Running Shoes",
  "slug": "air-max-running-shoes",
  "description": "Lightweight running shoes with air cushioning",
  "short_description": "Lightweight air-cushioned running shoes",
  "price": 119.99,
  "compare_at_price": 149.99,
  "category_id": "cat-123",
  "brand": "Nike",
  "stock_quantity": 30,
  "tags": ["running", "sports", "footwear"],
  "is_active": true
}
```

**Response:** `201 Created`
```json
{
  "id": "550e8400-e29b-41d4-a716-446655440001",
  "sku": "SHOE-RUN-002",
  "name": "Air Max Running Shoes",
  "slug": "air-max-running-shoes",
  "price": 119.99,
  "created_at": "2025-10-17T15:00:00Z"
}
```

**Errors:**
- `401 Unauthorized`: Not authenticated
- `403 Forbidden`: Insufficient permissions
- `409 Conflict`: SKU or slug already exists

---

### Cart Endpoints

#### GET /v1/cart
Get current user's cart or guest cart by session.

**Authentication:** Optional (session-based for guests)

**Response:** `200 OK`
```json
{
  "id": "cart-123",
  "user_id": "user-456",
  "items": [
    {
      "id": "item-789",
      "product_id": "550e8400-e29b-41d4-a716-446655440000",
      "product_name": "Ultra Boost Running Shoes",
      "product_sku": "SHOE-RUN-001",
      "product_image": "https://cdn.shopflow.com/products/shoe-001-thumb.jpg",
      "variant_id": "var-001",
      "variant_name": "Large / Black",
      "quantity": 2,
      "price": 129.99,
      "subtotal": 259.98
    }
  ],
  "subtotal": 259.98,
  "discount_amount": 26.00,
  "tax_amount": 20.80,
  "total": 254.78,
  "coupon_code": "SAVE10",
  "item_count": 2,
  "created_at": "2025-10-17T10:00:00Z",
  "updated_at": "2025-10-17T14:30:00Z"
}
```

---

#### POST /v1/cart/items
Add item to cart.

**Request:**
```json
{
  "product_id": "550e8400-e29b-41d4-a716-446655440000",
  "variant_id": "var-001",
  "quantity": 1
}
```

**Response:** `200 OK`
```json
{
  "id": "cart-123",
  "items": [...],
  "subtotal": 389.97,
  "total": 409.47,
  "item_count": 3
}
```

**Errors:**
- `400 Bad Request`: Invalid product or quantity
- `422 Unprocessable Entity`: Insufficient stock

---

#### PUT /v1/cart/items/{item_id}
Update cart item quantity.

**Request:**
```json
{
  "quantity": 3
}
```

**Response:** `200 OK`
```json
{
  "id": "cart-123",
  "items": [...],
  "subtotal": 389.97,
  "total": 409.47,
  "item_count": 3
}
```

---

#### DELETE /v1/cart/items/{item_id}
Remove item from cart.

**Response:** `200 OK`
```json
{
  "id": "cart-123",
  "items": [...],
  "subtotal": 259.98,
  "total": 272.48,
  "item_count": 2
}
```

---

#### POST /v1/cart/coupon
Apply coupon code to cart.

**Request:**
```json
{
  "coupon_code": "SAVE10"
}
```

**Response:** `200 OK`
```json
{
  "id": "cart-123",
  "items": [...],
  "subtotal": 259.98,
  "discount_amount": 26.00,
  "total": 254.78,
  "coupon_code": "SAVE10"
}
```

**Errors:**
- `404 Not Found`: Invalid coupon code
- `422 Unprocessable Entity`: Coupon not applicable

---

### Order Endpoints

#### POST /v1/orders
Create order from cart.

**Authentication:** Required

**Request:**
```json
{
  "shipping_address": {
    "first_name": "John",
    "last_name": "Doe",
    "address_line1": "123 Main St",
    "address_line2": "Apt 4B",
    "city": "New York",
    "state": "NY",
    "postal_code": "10001",
    "country": "US",
    "phone": "+12125551234"
  },
  "billing_address": {
    "first_name": "John",
    "last_name": "Doe",
    "address_line1": "123 Main St",
    "city": "New York",
    "state": "NY",
    "postal_code": "10001",
    "country": "US",
    "phone": "+12125551234"
  },
  "shipping_method": "standard",
  "payment_method": "stripe",
  "notes": "Please leave at door"
}
```

**Response:** `201 Created`
```json
{
  "id": "order-789",
  "order_number": "SF-2025-001234",
  "status": "pending",
  "payment_status": "pending",
  "items": [
    {
      "id": "item-001",
      "product_id": "550e8400-e29b-41d4-a716-446655440000",
      "product_name": "Ultra Boost Running Shoes",
      "product_sku": "SHOE-RUN-001",
      "variant_name": "Large / Black",
      "quantity": 2,
      "price": 129.99,
      "subtotal": 259.98,
      "total": 259.98
    }
  ],
  "subtotal": 259.98,
  "discount_amount": 26.00,
  "tax_amount": 20.80,
  "shipping_amount": 9.99,
  "total": 264.77,
  "currency": "USD",
  "customer_email": "user@example.com",
  "shipping_address": {...},
  "payment_intent": {
    "client_secret": "pi_xxx_secret_xxx",
    "amount": 26477,
    "currency": "usd"
  },
  "created_at": "2025-10-17T15:00:00Z"
}
```

**Errors:**
- `400 Bad Request`: Invalid address or cart empty
- `422 Unprocessable Entity`: Stock validation failed

---

#### GET /v1/orders
List user's orders.

**Authentication:** Required

**Query Parameters:**
- `page` (integer, default: 1)
- `page_size` (integer, default: 20)
- `status` (string): Filter by status

**Response:** `200 OK`
```json
{
  "orders": [
    {
      "id": "order-789",
      "order_number": "SF-2025-001234",
      "status": "delivered",
      "payment_status": "paid",
      "total": 264.77,
      "currency": "USD",
      "item_count": 2,
      "created_at": "2025-10-15T15:00:00Z",
      "delivered_at": "2025-10-17T10:30:00Z"
    }
  ],
  "total": 15,
  "page": 1,
  "page_size": 20,
  "total_pages": 1
}
```

---

#### GET /v1/orders/{order_id}
Get order details.

**Authentication:** Required

**Response:** `200 OK`
```json
{
  "id": "order-789",
  "order_number": "SF-2025-001234",
  "status": "shipped",
  "payment_status": "paid",
  "items": [...],
  "subtotal": 259.98,
  "discount_amount": 26.00,
  "tax_amount": 20.80,
  "shipping_amount": 9.99,
  "total": 264.77,
  "currency": "USD",
  "customer_email": "user@example.com",
  "shipping_address": {...},
  "billing_address": {...},
  "tracking_number": "1Z999AA10123456784",
  "tracking_url": "https://wwwapps.ups.com/tracking/tracking.cgi?tracknum=1Z999AA10123456784",
  "created_at": "2025-10-15T15:00:00Z",
  "confirmed_at": "2025-10-15T15:05:00Z",
  "shipped_at": "2025-10-16T09:00:00Z"
}
```

**Errors:**
- `404 Not Found`: Order not found
- `403 Forbidden`: Order doesn't belong to user

---

#### POST /v1/orders/{order_id}/cancel
Cancel an order.

**Authentication:** Required

**Response:** `200 OK`
```json
{
  "id": "order-789",
  "order_number": "SF-2025-001234",
  "status": "cancelled",
  "cancelled_at": "2025-10-17T15:30:00Z"
}
```

**Errors:**
- `422 Unprocessable Entity`: Order cannot be cancelled (already shipped)

---

### Payment Endpoints

#### POST /v1/payments/create-intent
Create a payment intent for Stripe.

**Authentication:** Required

**Request:**
```json
{
  "order_id": "order-789"
}
```

**Response:** `200 OK`
```json
{
  "client_secret": "pi_3Abc123456_secret_xyz789",
  "payment_intent_id": "pi_3Abc123456",
  "amount": 26477,
  "currency": "usd"
}
```

---

#### POST /v1/payments/webhook
Webhook endpoint for payment provider callbacks.

**Authentication:** Webhook signature validation

**Request:** (varies by provider)

**Response:** `200 OK`

---

### Review Endpoints

#### POST /v1/products/{product_id}/reviews
Create a product review.

**Authentication:** Required

**Request:**
```json
{
  "order_id": "order-789",
  "rating": 5,
  "title": "Excellent running shoes!",
  "comment": "Very comfortable and great quality. Highly recommend!"
}
```

**Response:** `201 Created`
```json
{
  "id": "review-456",
  "product_id": "550e8400-e29b-41d4-a716-446655440000",
  "user_id": "user-123",
  "rating": 5,
  "title": "Excellent running shoes!",
  "comment": "Very comfortable and great quality. Highly recommend!",
  "is_verified_purchase": true,
  "created_at": "2025-10-17T15:45:00Z"
}
```

---

#### GET /v1/products/{product_id}/reviews
Get product reviews.

**Query Parameters:**
- `page` (integer, default: 1)
- `page_size` (integer, default: 20)
- `sort` (string): `helpful`, `recent`, `rating_high`, `rating_low`

**Response:** `200 OK`
```json
{
  "reviews": [
    {
      "id": "review-456",
      "user": {
        "first_name": "John",
        "last_name": "D."
      },
      "rating": 5,
      "title": "Excellent running shoes!",
      "comment": "Very comfortable and great quality.",
      "is_verified_purchase": true,
      "helpful_count": 12,
      "created_at": "2025-10-17T15:45:00Z"
    }
  ],
  "total": 128,
  "page": 1,
  "page_size": 20,
  "average_rating": 4.5,
  "rating_distribution": {
    "5": 75,
    "4": 35,
    "3": 10,
    "2": 5,
    "1": 3
  }
}
```

---

### Error Response Format

All API errors follow this structure:

```json
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Validation failed",
    "details": [
      {
        "field": "email",
        "message": "Invalid email format"
      }
    ],
    "request_id": "req_abc123",
    "timestamp": "2025-10-17T15:50:00Z"
  }
}
```

### Standard Error Codes

| HTTP Status | Error Code | Description |
|-------------|------------|-------------|
| 400 | BAD_REQUEST | Invalid request format or parameters |
| 401 | UNAUTHORIZED | Authentication required or failed |
| 403 | FORBIDDEN | Insufficient permissions |
| 404 | NOT_FOUND | Resource not found |
| 409 | CONFLICT | Resource already exists |
| 422 | UNPROCESSABLE_ENTITY | Business logic validation failed |
| 429 | RATE_LIMIT_EXCEEDED | Too many requests |
| 500 | INTERNAL_SERVER_ERROR | Server error |
| 503 | SERVICE_UNAVAILABLE | Service temporarily unavailable |

### Rate Limiting

**Headers:**
```
X-RateLimit-Limit: 100
X-RateLimit-Remaining: 95
X-RateLimit-Reset: 1634483400
```

**Limits:**
- Authenticated users: 1000 requests/hour
- Guest users: 100 requests/hour
- Admin users: 5000 requests/hour

---

## 8. Non-Functional Requirements

### Performance Requirements

#### Response Time Targets
- **API Endpoints**:
  - Product listing: < 200ms (p95)
  - Product detail: < 150ms (p95)
  - Cart operations: < 100ms (p95)
  - Order creation: < 500ms (p95)
  - Search queries: < 300ms (p95)

- **Database Queries**:
  - Simple queries: < 10ms
  - Complex queries with joins: < 50ms
  - Full-text search: < 100ms

#### Throughput
- Support 10,000 concurrent users
- Handle 1,000 requests per second (sustained)
- Handle 5,000 requests per second (peak)

#### Resource Limits
- Maximum request payload: 10MB
- Maximum response size: 5MB
- Database connection pool: 20 connections per service
- Redis cache hit ratio: > 80%

### Scalability Requirements

#### Horizontal Scaling
- All services must be stateless
- Support auto-scaling based on CPU (> 70%) and memory (> 80%)
- Minimum 2 instances, maximum 10 instances per service

#### Database Scaling
- Read replicas for read-heavy operations
- Connection pooling with PgBouncer
- Partition large tables (orders, reviews) by date

#### Caching Strategy
- Redis for:
  - Session data (TTL: 24 hours)
  - Product catalog (TTL: 1 hour)
  - Cart data (TTL: 30 days)
  - Rate limiting counters
- CDN for static assets and product images

### Security Requirements

#### Authentication & Authorization
- JWT tokens with RS256 algorithm
- Password requirements:
  - Minimum 8 characters
  - Must include uppercase, lowercase, number, special character
  - Password hashing with bcrypt (cost: 12)
- Session management:
  - Access token expiry: 24 hours
  - Refresh token expiry: 30 days
  - Automatic session termination after 7 days of inactivity

#### Data Protection
- All data encrypted at rest (AES-256)
- All data encrypted in transit (TLS 1.3)
- PII data masking in logs
- Secure key management with AWS KMS or HashiCorp Vault

#### Payment Security
- PCI DSS Level 1 compliance
- Never store full credit card numbers
- Store only last 4 digits and card brand
- Use payment provider tokenization
- 3D Secure authentication for high-value transactions

#### API Security
- Rate limiting (100 req/min per IP)
- Request validation and sanitization
- SQL injection prevention via ORM
- XSS protection with CSP headers
- CSRF protection for web clients
- API key rotation every 90 days

#### Vulnerability Management
- Regular security audits (quarterly)
- Dependency scanning in CI/CD
- Automated vulnerability patching
- Bug bounty program

### Availability & Reliability

#### Uptime SLA
- 99.9% uptime (43.8 minutes downtime/month)
- 99.5% uptime for maintenance windows

#### Disaster Recovery
- Recovery Time Objective (RTO): 4 hours
- Recovery Point Objective (RPO): 1 hour
- Daily database backups retained for 30 days
- Point-in-time recovery for last 7 days
- Multi-region deployment for production

#### Fault Tolerance
- Circuit breakers for external service calls
- Retry logic with exponential backoff
- Graceful degradation when services are unavailable
- Health checks for all services
- Automatic failover for database

### Monitoring & Observability

#### Metrics Collection
- **Application Metrics**:
  - Request rate, error rate, duration (RED metrics)
  - API endpoint performance
  - Database query performance
  - Cache hit/miss ratio
  - Queue depth and processing time

- **Infrastructure Metrics**:
  - CPU, memory, disk usage
  - Network I/O
  - Container resource utilization

#### Logging
- **Log Levels**: DEBUG, INFO, WARNING, ERROR, CRITICAL
- **Log Format**: Structured JSON logs
- **Log Retention**: 30 days in hot storage, 1 year in cold storage
- **Log Contents**:
  - Request ID for correlation
  - User ID (when available)
  - Timestamp
  - Service name
  - Error stack traces

#### Alerting
- Alert on:
  - Error rate > 1%
  - Response time > 1 second (p95)
  - CPU usage > 80%
  - Memory usage > 85%
  - Disk usage > 80%
  - Failed deployments
  - Payment failures > 5%

#### Distributed Tracing
- Trace all requests across services
- OpenTelemetry integration
- Correlation IDs in all logs

### Testing Requirements

#### Unit Tests
- Code coverage: > 80%
- Test all business logic
- Mock external dependencies
- Run on every commit

#### Integration Tests
- Test API endpoints end-to-end
- Test database interactions
- Test external service integrations
- Run before deployment

#### Performance Tests
- Load testing: Simulate 10,000 concurrent users
- Stress testing: Find breaking points
- Endurance testing: 24-hour sustained load
- Run weekly on staging

#### Security Tests
- OWASP Top 10 vulnerability scanning
- Penetration testing (quarterly)
- Dependency vulnerability scanning
- SQL injection and XSS testing

### Compliance Requirements

#### Data Privacy
- GDPR compliance
- CCPA compliance
- Right to be forgotten implementation
- Data portability support
- Privacy policy and terms of service

#### Auditing
- Audit trail for all data modifications
- User activity logging
- Admin action logging
- Retention period: 7 years

#### Accessibility
- WCAG 2.1 AA compliance for frontend
- Keyboard navigation support
- Screen reader compatibility
- Color contrast ratios

---

## 9. Deployment & Operations

### Development Environment
```yaml
# docker-compose.yml
version: '3.8'
services:
  api:
    build: .
    ports:
      - "8000:8000"
    environment:
      - DATABASE_URL=postgresql://user:pass@postgres:5432/shopflow
      - REDIS_URL=redis://redis:6379
    depends_on:
      - postgres
      - redis
      
  postgres:
    image: postgres:15
    environment:
      - POSTGRES_DB=shopflow
      - POSTGRES_USER=user
      - POSTGRES_PASSWORD=pass
    volumes:
      - postgres_data:/var/lib/postgresql/data
      
  redis:
    image: redis:7-alpine
    
  elasticsearch:
    image: elasticsearch:8.9.0
    environment:
      - discovery.type=single-node
      - "ES_JAVA_OPTS=-Xms512m -Xmx512m"
```

### Production Deployment

#### Infrastructure
- **Kubernetes** for container orchestration
- **Helm charts** for deployment management
- **AWS/GCP** cloud provider
- **Terraform** for infrastructure as code

#### CI/CD Pipeline
1. Code push to GitHub
2. Run linters and formatters
3. Run unit tests
4. Build Docker image
5. Push to container registry
6. Run integration tests
7. Deploy to staging
8. Run smoke tests
9. Manual approval
10. Deploy to production
11. Run health checks
12. Rollback on failure

#### Monitoring Stack
- **Prometheus** for metrics collection
- **Grafana** for visualization
- **Loki** for log aggregation
- **Jaeger** for distributed tracing
- **PagerDuty** for alerting

---

## 10. Success Criteria

### Technical Metrics
- [ ] All APIs documented with OpenAPI spec
- [ ] 80%+ code coverage
- [ ] < 200ms average API response time
- [ ] 99.9% uptime achieved
- [ ] Zero critical security vulnerabilities
- [ ] All tests passing

### Business Metrics
- [ ] Support 10,000+ products in catalog
- [ ] Process 1,000+ orders per day
- [ ] < 2% cart abandonment rate
- [ ] < 1% payment failure rate
- [ ] Customer satisfaction score > 4.5/5

### User Experience
- [ ] Page load times < 2 seconds
- [ ] Mobile responsive design
- [ ] Accessibility compliance (WCAG 2.1 AA)
- [ ] Multi-language support
- [ ] Intuitive checkout flow (< 5 steps)

---

## 11. Assumptions & Constraints

### Assumptions
- Users have modern web browsers (Chrome, Firefox, Safari, Edge - latest 2 versions)
- Mobile users have iOS 13+ or Android 8+
- Payment providers (Stripe, PayPal) are available and operational
- Email service provider is configured
- SSL certificates are managed externally
- CDN is configured for static assets

### Constraints
- Initial launch supports USD only (multi-currency in future)
- English language only initially
- US shipping addresses only for MVP
- Maximum 1000 SKUs per product (for variants)
- Maximum 100 items per cart
- Maximum image size: 5MB per image

### Technical Debt & Future Enhancements
- [ ] Multi-currency support
- [ ] Multi-language support (i18n)
- [ ] Advanced inventory management
- [ ] Warehouse management system integration
- [ ] Subscription/recurring orders
- [ ] Loyalty program
- [ ] Gift cards
- [ ] B2B wholesale portal
- [ ] Mobile app (native)
- [ ] Real-time order tracking
- [ ] Live chat support

---

## Appendix

### Glossary
- **SKU**: Stock Keeping Unit - unique identifier for each product/variant
- **Cart abandonment**: When user adds items to cart but doesn't complete purchase
- **PCI DSS**: Payment Card Industry Data Security Standard
- **GDPR**: General Data Protection Regulation
- **RPO**: Recovery Point Objective - maximum data loss acceptable
- **RTO**: Recovery Time Objective - maximum downtime acceptable

### References
- [REST API Best Practices](https://restfulapi.net/)
- [FastAPI Documentation](https://fastapi.tiangolo.com/)
- [PostgreSQL Documentation](https://www.postgresql.org/docs/)
- [Stripe API Documentation](https://stripe.com/docs/api)
- [OWASP Top 10](https://owasp.org/www-project-top-ten/)

---

**Document Version**: 1.0  
**Last Updated**: 2025-10-17  
**Status**: Draft for Review  
**Authors**: ShopFlow Engineering Team  
**Reviewers**: Product, Engineering, Security Teams
