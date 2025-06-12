# AuthPerf Pro Wiki 📖

> **Crafted from the ashes of "Can we make it faster? Like, right now?" by Workshore team**

Welcome to the comprehensive wiki for AuthPerf Pro - the specialized performance testing tool for authenticated web applications, with native support for Memberstack and Webflow.


## Overview

### What is AuthPerf Pro?

AuthPerf Pro is a React-based performance testing tool specifically designed to test authenticated web applications. Unlike traditional performance testing tools that get redirected to login pages, AuthPerf Pro can inject authentication tokens and test the actual user experience behind authentication barriers.

### Key Capabilities

- **🔐 Authentication-First Testing**: Native support for Memberstack, cookies, localStorage, and bearer tokens
- **📊 Real Browser Simulation**: Headless browser testing that captures actual network requests and API calls
- **🔍 Comprehensive Analysis**: Detailed waterfall charts, Core Web Vitals, and security auditing
- **⚡ Performance Optimization**: Actionable recommendations specific to authenticated applications
- **🛡️ Security Auditing**: Token exposure detection and security header analysis

### Why AuthPerf Pro Exists

Traditional performance testing tools fail when testing authenticated applications because they:
- Get redirected to login pages
- Can't simulate authenticated sessions
- Miss API call latency and token routing
- Don't show the real user experience

AuthPerf Pro solves these problems by:
- Injecting auth tokens before page load
- Waiting for Memberstack and gated content
- Capturing all authenticated API calls
- Showing what authenticated users actually see

---

## Getting Started

### Prerequisites

- Node.js 18+ and npm
- Modern web browser
- Basic understanding of React and TypeScript

### Installation

```bash
# Clone the repository
git clone <repository-url>
cd authperf-pro

# Install dependencies
npm install

# Start development server
npm run dev

# Build for production
npm run build
```

### Quick Start

1. **Configure Your Test**
   - Enter your target URL (the authenticated page you want to test)
   - Select authentication method (Memberstack, Cookie, etc.)
   - Provide authentication token
   - Choose test scope (full-page, API-only, or assets-only)

2. **Run the Test**
   - Click "Start Authenticated Test"
   - Watch real-time progress through authentication and analysis phases
   - View comprehensive results when complete

3. **Analyze Results**
   - Review Core Web Vitals and performance metrics
   - Examine network waterfall and API call analysis
   - Check security findings and recommendations
   - Export detailed reports

---

## Architecture

### Project Structure

```
src/
├── components/          # React components
│   ├── TestConfigurationForm.tsx
│   ├── TestExecution.tsx
│   ├── ResultsDisplay.tsx
│   └── ...
├── services/           # Business logic
│   ├── AuthenticatedTestService.ts
│   └── PerformanceTestService.ts
├── types/              # TypeScript definitions
│   └── index.ts
├── utils/              # Helper functions
└── App.tsx             # Main application
```

### Core Services

#### AuthenticatedTestService

The main service responsible for:
- Managing test lifecycle
- Simulating headless browser sessions
- Handling authentication injection
- Capturing network requests and API calls
- Generating performance metrics

#### PerformanceTestService  

Complementary service for:
- Advanced performance analysis
- Waterfall data generation
- Recommendation engine
- Multi-environment testing

### Component Architecture

- **TestConfigurationForm**: Handles test setup and validation
- **TestExecution**: Shows real-time test progress and status
- **ResultsDisplay**: Comprehensive results visualization
- **Modular Design**: Each component has single responsibility

---

## Features

### Authentication Methods

#### Memberstack Integration
```typescript
{
  authMethod: 'memberstack',
  authToken: 'ms_token_...',
  waitForSelector: '[data-ms-content]'
}
```

#### Cookie-Based Authentication
```typescript
{
  authMethod: 'cookie',
  authToken: 'session_token_value',
  tokenName: 'sessionToken'
}
```

#### Bearer Token
```typescript
{
  authMethod: 'bearer',
  authToken: 'eyJhbGciOiJIUzI1NiIs...'
}
```

#### Local Storage
```typescript
{
  authMethod: 'localStorage',
  authToken: 'stored_token_value',
  tokenName: 'authToken'
}
```

### Performance Metrics

#### Core Web Vitals
- **First Contentful Paint (FCP)**: Time to first visible content
- **Largest Contentful Paint (LCP)**: Time to largest content element
- **First Input Delay (FID)**: Time to interactive
- **Cumulative Layout Shift (CLS)**: Visual stability metric
- **Time to First Byte (TTFB)**: Server response time

#### Authentication-Specific Metrics
- **Memberstack Ready Time**: Time for auth scripts to load
- **Gated Content Visible**: Time for protected content to appear
- **Token Injection Success**: Authentication validation status
- **Redirect Handling**: Login redirect management

#### API Performance
- **Total API Calls**: Count of all API requests
- **Average Response Time**: Mean API response duration
- **Authenticated vs Unauthenticated**: Performance comparison
- **Slowest/Fastest Endpoints**: API performance extremes
- **Failure Rate**: Percentage of failed requests

### Security Analysis

#### Token Exposure Detection
- Console log scanning for exposed tokens
- Network request header analysis
- Local storage security review
- Cookie security configuration

#### Security Headers
- Content Security Policy (CSP)
- X-Frame-Options
- X-Content-Type-Options
- Strict-Transport-Security
- X-XSS-Protection

#### SSL/TLS Analysis
- Certificate validation
- Protocol version checking
- Cipher suite analysis
- Security grade assignment

### Network Analysis

#### Request Waterfall
- Visual timeline of all network requests
- Blocking request identification
- Critical path analysis
- Resource prioritization review

#### Asset Optimization
- Uncompressed asset detection
- Cache efficiency analysis
- Largest asset identification
- Optimization recommendations

---

## Development Guide

### Code Standards

#### TypeScript Guidelines
```typescript
// ✅ Good: Proper type definitions
interface TestConfiguration {
  targetUrl: string;
  authMethod: 'memberstack' | 'cookie' | 'localStorage' | 'bearer';
  authToken: string;
}

// ❌ Bad: Using 'any' type
const config: any = { ... };
```

#### React Best Practices
```typescript
// ✅ Good: Functional component with proper typing
interface Props {
  testResult: TestResult;
  onExport: (format: string) => void;
}

const ResultsDisplay: React.FC<Props> = ({ testResult, onExport }) => {
  const [selectedTab, setSelectedTab] = useState<string>('overview');
  // ...
};

// ❌ Bad: Missing types and unclear props
const ResultsDisplay = (props) => {
  // ...
};
```

#### State Management
```typescript
// ✅ Good: Clear state structure
const [currentTest, setCurrentTest] = useState<TestResult | null>(null);
const [isLoading, setIsLoading] = useState<boolean>(false);

// ✅ Good: Custom hook for complex logic
const useTestExecution = (testId: string) => {
  const [progress, setProgress] = useState(0);
  const [status, setStatus] = useState<TestStatus>('idle');
  // ...
};
```

### Adding New Features

#### 1. Define Types
```typescript
// src/types/index.ts
export interface NewFeature {
  id: string;
  name: string;
  configuration: FeatureConfig;
}
```

#### 2. Create Service Method
```typescript
// src/services/AuthenticatedTestService.ts
async analyzeNewFeature(config: FeatureConfig): Promise<FeatureResult> {
  // Implementation
}
```

#### 3. Build UI Component
```typescript
// src/components/NewFeatureComponent.tsx
const NewFeatureComponent: React.FC<Props> = ({ ... }) => {
  return (
    <div className="bg-white rounded-xl shadow-lg p-6">
      {/* Component content */}
    </div>
  );
};
```

#### 4. Integrate with Main App
```typescript
// src/App.tsx
import { NewFeatureComponent } from './components/NewFeatureComponent';

// Add to main render
<NewFeatureComponent {...props} />
```

### Testing Strategy

#### Component Testing
```typescript
// Use React Testing Library
import { render, screen, fireEvent } from '@testing-library/react';

test('should start test when button clicked', () => {
  render(<TestConfigurationForm onStartTest={mockFn} />);
  fireEvent.click(screen.getByText('Start Test'));
  expect(mockFn).toHaveBeenCalled();
});
```

#### Service Testing
```typescript
// Test authentication service
test('should inject Memberstack token correctly', async () => {
  const service = AuthenticatedTestService.getInstance();
  const result = await service.injectMemberstackToken(config);
  expect(result.injectionSuccess).toBe(true);
});
```

---

## API Reference

### TestConfiguration Interface

```typescript
interface TestConfiguration {
  targetUrl: string;                    // URL to test
  authMethod: AuthMethod;               // Authentication method
  authToken: string;                    // Token value
  tokenName?: string;                   // Token identifier
  waitForSelector?: string;             // Element to wait for
  testScope: 'full-page' | 'api-only' | 'assets-only';
  includeScreenshot: boolean;           // Capture screenshots
  performanceThresholds: {              // Performance benchmarks
    ttfb: number;
    fcp: number;
    lcp: number;
    apiResponse: number;
  };
}
```

### TestResult Interface

```typescript
interface TestResult {
  id: string;                          // Unique test identifier
  timestamp: Date;                     // Test execution time
  configuration: TestConfiguration;    // Test settings
  authentication: AuthenticationDetails;
  performance: PerformanceMetrics;
  networkRequests: NetworkRequest[];
  apiCalls: ApiCall[];
  assets: AssetAnalysis;
  security: SecurityAnalysis;
  screenshot?: string;                 // Base64 screenshot
  status: 'running' | 'completed' | 'failed';
  duration: number;                    // Test duration in ms
  recommendations: Recommendation[];
  waterfallData: WaterfallData;
}
```

### Service Methods

#### AuthenticatedTestService

```typescript
class AuthenticatedTestService {
  // Start a new authenticated test
  async startTest(config: TestConfiguration): Promise<string>
  
  // Get test result by ID
  getTestResult(testId: string): TestResult | null
  
  // Get all active tests
  getActiveTests(): TestResult[]
  
  // Cancel running test
  cancelTest(testId: string): void
}
```

#### PerformanceTestService

```typescript
class PerformanceTestService {
  // Generate comprehensive performance analysis
  async analyzePerformance(config: TestConfiguration): Promise<PerformanceMetrics>
  
  // Create optimization recommendations
  generateRecommendations(metrics: PerformanceMetrics): Recommendation[]
  
  // Export test results
  exportResults(testResult: TestResult, format: 'json' | 'pdf' | 'html'): Blob
}
```

---

## Configuration

### Environment Variables

Create a `.env` file for local development:

```bash
# API Configuration
VITE_API_BASE_URL=http://localhost:3000
VITE_API_TIMEOUT=30000

# Feature Flags
VITE_ENABLE_SCREENSHOTS=true
VITE_ENABLE_SECURITY_SCAN=true
VITE_ENABLE_MEMBERSTACK_DEBUG=false

# Performance Thresholds
VITE_DEFAULT_TTFB_THRESHOLD=500
VITE_DEFAULT_FCP_THRESHOLD=1500
VITE_DEFAULT_LCP_THRESHOLD=2500
```

### Build Configuration

#### Development Build
```bash
npm run dev          # Start dev server
npm run dev:debug    # Start with debug logging
npm run dev:https    # Start with HTTPS
```

#### Production Build
```bash
npm run build        # Standard production build
npm run build:analyze # Build with bundle analysis
npm run preview      # Preview production build
```

### Performance Thresholds

Default performance benchmarks:

```typescript
const DEFAULT_THRESHOLDS = {
  ttfb: 500,           // Time to First Byte
  fcp: 1500,           // First Contentful Paint
  lcp: 2500,           // Largest Contentful Paint
  fid: 100,            // First Input Delay
  cls: 0.1,            // Cumulative Layout Shift
  apiResponse: 300     // API Response Time
};
```

### Memberstack Configuration

```typescript
const MEMBERSTACK_CONFIG = {
  scriptLoadTimeout: 5000,      // Max time to wait for Memberstack
  tokenRefreshInterval: 300000, // Token refresh interval
  gatedContentSelector: '[data-ms-content="protected"]',
  authCheckInterval: 1000       // Authentication status check interval
};
```

---

## Testing Methodologies

### Authentication Testing Strategies

#### 1. Token Injection Testing
```typescript
// Test token injection before page load
const testTokenInjection = async (config: TestConfiguration) => {
  const injectionResult = await injectAuthToken(config);
  assert(injectionResult.success, 'Token injection failed');
  assert(injectionResult.tokenPresent, 'Token not found after injection');
};
```

#### 2. Gated Content Verification
```typescript
// Verify protected content becomes visible
const testGatedContent = async (testResult: TestResult) => {
  const { gatedContentLoaded, gatedContentVisible } = testResult.performance.loadingMetrics;
  assert(gatedContentLoaded, 'Gated content did not load');
  assert(gatedContentVisible < 5000, 'Gated content took too long to appear');
};
```

#### 3. API Authentication Testing
```typescript
// Test authenticated API calls
const testApiAuthentication = async (apiCalls: ApiCall[]) => {
  const authenticatedCalls = apiCalls.filter(call => call.isAuthenticated);
  assert(authenticatedCalls.length > 0, 'No authenticated API calls found');
  
  authenticatedCalls.forEach(call => {
    assert(call.tokenUsed, `API call ${call.endpoint} did not use auth token`);
    assert(call.status < 400, `Authenticated call ${call.endpoint} failed`);
  });
};
```

### Performance Testing Patterns

#### 1. Core Web Vitals Validation
```typescript
const validateCoreWebVitals = (metrics: PerformanceMetrics) => {
  const { fcp, lcp, fid, cls, ttfb } = metrics.coreWebVitals;
  
  return {
    fcp: { value: fcp, status: fcp < 1800 ? 'good' : fcp < 3000 ? 'needs-improvement' : 'poor' },
    lcp: { value: lcp, status: lcp < 2500 ? 'good' : lcp < 4000 ? 'needs-improvement' : 'poor' },
    fid: { value: fid, status: fid < 100 ? 'good' : fid < 300 ? 'needs-improvement' : 'poor' },
    cls: { value: cls, status: cls < 0.1 ? 'good' : cls < 0.25 ? 'needs-improvement' : 'poor' },
    ttfb: { value: ttfb, status: ttfb < 800 ? 'good' : ttfb < 1800 ? 'needs-improvement' : 'poor' }
  };
};
```

#### 2. API Performance Analysis
```typescript
const analyzeApiPerformance = (apiCalls: ApiCall[]) => {
  const totalCalls = apiCalls.length;
  const averageResponseTime = apiCalls.reduce((sum, call) => sum + call.duration, 0) / totalCalls;
  const slowestCall = apiCalls.reduce((slowest, call) => 
    call.duration > slowest.duration ? call : slowest
  );
  const failedCalls = apiCalls.filter(call => call.failed).length;
  
  return {
    totalCalls,
    averageResponseTime,
    slowestCall,
    failureRate: failedCalls / totalCalls,
    recommendations: generateApiRecommendations(apiCalls)
  };
};
```

### Security Testing Approaches

#### 1. Token Exposure Detection
```typescript
const scanForTokenExposure = (networkRequests: NetworkRequest[]) => {
  const exposureRisks = [];
  
  networkRequests.forEach(request => {
    // Check for tokens in URL parameters
    if (request.url.includes('token=') || request.url.includes('auth=')) {
      exposureRisks.push({
        type: 'url_parameter',
        request: request.url,
        risk: 'high'
      });
    }
    
    // Check for tokens in request headers logged to console
    if (request.headers.request['Authorization']?.includes('Bearer')) {
      exposureRisks.push({
        type: 'auth_header',
        request: request.url,
        risk: 'medium'
      });
    }
  });
  
  return exposureRisks;
};
```

#### 2. Security Headers Analysis
```typescript
const analyzeSecurityHeaders = (response: Response) => {
  const requiredHeaders = [
    'X-Frame-Options',
    'X-Content-Type-Options',
    'X-XSS-Protection',
    'Strict-Transport-Security',
    'Content-Security-Policy'
  ];
  
  return requiredHeaders.map(header => ({
    name: header,
    present: response.headers.has(header),
    value: response.headers.get(header),
    recommendation: getHeaderRecommendation(header),
    severity: getHeaderSeverity(header)
  }));
};
```

---

## Troubleshooting

### Common Issues

#### Authentication Problems

**Issue**: Token injection fails
```
Error: Authentication token injection failed
```

**Solutions**:
1. Verify token format and validity
2. Check token expiration
3. Ensure correct authentication method selected
4. Validate target URL accessibility

**Issue**: Gated content not loading
```
Warning: Gated content not visible after authentication
```

**Solutions**:
1. Check `waitForSelector` configuration
2. Verify Memberstack script loading
3. Increase timeout values
4. Test token manually in browser

#### Performance Testing Issues

**Issue**: Network requests timing out
```
Error: Network request timeout after 30000ms
```

**Solutions**:
1. Increase timeout threshold
2. Check network connectivity
3. Verify target server availability
4. Test with simpler page first

**Issue**: Inconsistent performance results
```
Warning: High variance in performance metrics
```

**Solutions**:
1. Run multiple test iterations
2. Clear browser cache between tests
3. Test at different times of day
4. Check for background processes

#### Configuration Problems

**Issue**: Invalid test configuration
```
Error: Test configuration validation failed
```

**Solutions**:
1. Verify all required fields completed
2. Check URL format (include https://)
3. Validate authentication token format
4. Review performance thresholds

### Debug Mode

Enable debug logging for detailed troubleshooting:

```typescript
// Enable debug mode
localStorage.setItem('authperf_debug', 'true');

// View debug logs
console.log('AuthPerf Debug Logs:', getDebugLogs());
```

### Performance Optimization

#### For Large Applications
```typescript
const LARGE_APP_CONFIG = {
  testScope: 'api-only',           // Focus on API performance
  includeScreenshot: false,        // Disable screenshots
  performanceThresholds: {
    ttfb: 1000,                    // Relaxed thresholds
    fcp: 3000,
    lcp: 5000,
    apiResponse: 500
  }
};
```

#### For API-Heavy Applications
```typescript
const API_FOCUSED_CONFIG = {
  testScope: 'api-only',
  authMethod: 'bearer',
  waitForSelector: null,           // Skip DOM waiting
  apiTimeout: 10000               // Extended API timeout
};
```

---

## Contributing

### Getting Started

1. **Fork the repository**
2. **Create feature branch**: `git checkout -b feature/new-feature`
3. **Follow development guidelines** (see Architecture section)
4. **Write tests** for new functionality
5. **Update documentation** as needed
6. **Submit pull request**

### Development Workflow

```bash
# Setup development environment
npm install
npm run dev

# Run linting
npm run lint
npm run lint:fix

# Run tests
npm test
npm run test:coverage

# Build and verify
npm run build
npm run preview
```

### Code Review Checklist

- [ ] TypeScript types properly defined
- [ ] React components follow best practices
- [ ] Performance impact considered
- [ ] Security implications reviewed
- [ ] Tests written and passing
- [ ] Documentation updated
- [ ] Accessibility guidelines followed

### Pull Request Template

```markdown
## Description
Brief description of changes

## Type of Change
- [ ] Bug fix
- [ ] New feature
- [ ] Breaking change
- [ ] Documentation update

## Testing
- [ ] Manual testing completed
- [ ] Unit tests added/updated
- [ ] Integration tests verified

## Checklist
- [ ] Code follows style guidelines
- [ ] Self-review completed
- [ ] Tests pass
- [ ] Documentation updated
```

---

## Support & Resources

### Community
- **GitHub Issues**: Report bugs and request features
- **Discussions**: Community Q&A and feature discussions
- **Wiki**: Comprehensive documentation and guides

### Documentation
- **API Reference**: Complete interface documentation
- **Examples**: Sample configurations and use cases
- **Best Practices**: Performance and security guidelines

### Contact
- **Team**: Workshore Development Team
- **Email**: [Contact information]
- **Website**: [Project website]

---

*This wiki is maintained by the Workshore team and the AuthPerf Pro community. Contributions and improvements are welcome!*# AuthPerf Pro Wiki 📖

> **Crafted from the ashes of "Can we make it faster? Like, right now?" by Workshore team**

Welcome to the comprehensive wiki for AuthPerf Pro - the specialized performance testing tool for authenticated web applications, with native support for Memberstack and Webflow.

## Table of Contents

1. [[Overview](https://claude.ai/chat/03dc834c-5382-41c2-91b4-1d188d52f1e3#overview)](#overview)
2. [[Getting Started](https://claude.ai/chat/03dc834c-5382-41c2-91b4-1d188d52f1e3#getting-started)](#getting-started)
3. [[Architecture](https://claude.ai/chat/03dc834c-5382-41c2-91b4-1d188d52f1e3#architecture)](#architecture)
4. [[Features](https://claude.ai/chat/03dc834c-5382-41c2-91b4-1d188d52f1e3#features)](#features)
5. [[Development Guide](https://claude.ai/chat/03dc834c-5382-41c2-91b4-1d188d52f1e3#development-guide)](#development-guide)
6. [[API Reference](https://claude.ai/chat/03dc834c-5382-41c2-91b4-1d188d52f1e3#api-reference)](#api-reference)
7. [[Configuration](https://claude.ai/chat/03dc834c-5382-41c2-91b4-1d188d52f1e3#configuration)](#configuration)
8. [[Testing Methodologies](https://claude.ai/chat/03dc834c-5382-41c2-91b4-1d188d52f1e3#testing-methodologies)](#testing-methodologies)
9. [[Troubleshooting](https://claude.ai/chat/03dc834c-5382-41c2-91b4-1d188d52f1e3#troubleshooting)](#troubleshooting)
10. [[Contributing](https://claude.ai/chat/03dc834c-5382-41c2-91b4-1d188d52f1e3#contributing)](#contributing)

---

## Overview

### What is AuthPerf Pro?

AuthPerf Pro is a React-based performance testing tool specifically designed to test authenticated web applications. Unlike traditional performance testing tools that get redirected to login pages, AuthPerf Pro can inject authentication tokens and test the actual user experience behind authentication barriers.

### Key Capabilities

- **🔐 Authentication-First Testing**: Native support for Memberstack, cookies, localStorage, and bearer tokens
- **📊 Real Browser Simulation**: Headless browser testing that captures actual network requests and API calls
- **🔍 Comprehensive Analysis**: Detailed waterfall charts, Core Web Vitals, and security auditing
- **⚡ Performance Optimization**: Actionable recommendations specific to authenticated applications
- **🛡️ Security Auditing**: Token exposure detection and security header analysis

### Why AuthPerf Pro Exists

Traditional performance testing tools fail when testing authenticated applications because they:
- Get redirected to login pages
- Can't simulate authenticated sessions
- Miss API call latency and token routing
- Don't show the real user experience

AuthPerf Pro solves these problems by:
- Injecting auth tokens before page load
- Waiting for Memberstack and gated content
- Capturing all authenticated API calls
- Showing what authenticated users actually see

---

## Getting Started

### Prerequisites

- Node.js 18+ and npm
- Modern web browser
- Basic understanding of React and TypeScript

### Installation

```bash
# Clone the repository
git clone <repository-url>
cd authperf-pro

# Install dependencies
npm install

# Start development server
npm run dev

# Build for production
npm run build
```

### Quick Start

1. **Configure Your Test**
   - Enter your target URL (the authenticated page you want to test)
   - Select authentication method (Memberstack, Cookie, etc.)
   - Provide authentication token
   - Choose test scope (full-page, API-only, or assets-only)

2. **Run the Test**
   - Click "Start Authenticated Test"
   - Watch real-time progress through authentication and analysis phases
   - View comprehensive results when complete

3. **Analyze Results**
   - Review Core Web Vitals and performance metrics
   - Examine network waterfall and API call analysis
   - Check security findings and recommendations
   - Export detailed reports

---

## Architecture

### Project Structure

```
src/
├── components/          # React components
│   ├── TestConfigurationForm.tsx
│   ├── TestExecution.tsx
│   ├── ResultsDisplay.tsx
│   └── ...
├── services/           # Business logic
│   ├── AuthenticatedTestService.ts
│   └── PerformanceTestService.ts
├── types/              # TypeScript definitions
│   └── index.ts
├── utils/              # Helper functions
└── App.tsx             # Main application
```

### Core Services

#### AuthenticatedTestService

The main service responsible for:
- Managing test lifecycle
- Simulating headless browser sessions
- Handling authentication injection
- Capturing network requests and API calls
- Generating performance metrics

#### PerformanceTestService  

Complementary service for:
- Advanced performance analysis
- Waterfall data generation
- Recommendation engine
- Multi-environment testing

### Component Architecture

- **TestConfigurationForm**: Handles test setup and validation
- **TestExecution**: Shows real-time test progress and status
- **ResultsDisplay**: Comprehensive results visualization
- **Modular Design**: Each component has single responsibility

---

## Features

### Authentication Methods

#### Memberstack Integration
```typescript
{
  authMethod: 'memberstack',
  authToken: 'ms_token_...',
  waitForSelector: '[data-ms-content]'
}
```

#### Cookie-Based Authentication
```typescript
{
  authMethod: 'cookie',
  authToken: 'session_token_value',
  tokenName: 'sessionToken'
}
```

#### Bearer Token
```typescript
{
  authMethod: 'bearer',
  authToken: 'eyJhbGciOiJIUzI1NiIs...'
}
```

#### Local Storage
```typescript
{
  authMethod: 'localStorage',
  authToken: 'stored_token_value',
  tokenName: 'authToken'
}
```

### Performance Metrics

#### Core Web Vitals
- **First Contentful Paint (FCP)**: Time to first visible content
- **Largest Contentful Paint (LCP)**: Time to largest content element
- **First Input Delay (FID)**: Time to interactive
- **Cumulative Layout Shift (CLS)**: Visual stability metric
- **Time to First Byte (TTFB)**: Server response time

#### Authentication-Specific Metrics
- **Memberstack Ready Time**: Time for auth scripts to load
- **Gated Content Visible**: Time for protected content to appear
- **Token Injection Success**: Authentication validation status
- **Redirect Handling**: Login redirect management

#### API Performance
- **Total API Calls**: Count of all API requests
- **Average Response Time**: Mean API response duration
- **Authenticated vs Unauthenticated**: Performance comparison
- **Slowest/Fastest Endpoints**: API performance extremes
- **Failure Rate**: Percentage of failed requests

### Security Analysis

#### Token Exposure Detection
- Console log scanning for exposed tokens
- Network request header analysis
- Local storage security review
- Cookie security configuration

#### Security Headers
- Content Security Policy (CSP)
- X-Frame-Options
- X-Content-Type-Options
- Strict-Transport-Security
- X-XSS-Protection

#### SSL/TLS Analysis
- Certificate validation
- Protocol version checking
- Cipher suite analysis
- Security grade assignment

### Network Analysis

#### Request Waterfall
- Visual timeline of all network requests
- Blocking request identification
- Critical path analysis
- Resource prioritization review

#### Asset Optimization
- Uncompressed asset detection
- Cache efficiency analysis
- Largest asset identification
- Optimization recommendations

---

## Development Guide

### Code Standards

#### TypeScript Guidelines
```typescript
// ✅ Good: Proper type definitions
interface TestConfiguration {
  targetUrl: string;
  authMethod: 'memberstack' | 'cookie' | 'localStorage' | 'bearer';
  authToken: string;
}

// ❌ Bad: Using 'any' type
const config: any = { ... };
```

#### React Best Practices
```typescript
// ✅ Good: Functional component with proper typing
interface Props {
  testResult: TestResult;
  onExport: (format: string) => void;
}

const ResultsDisplay: React.FC<Props> = ({ testResult, onExport }) => {
  const [selectedTab, setSelectedTab] = useState<string>('overview');
  // ...
};

// ❌ Bad: Missing types and unclear props
const ResultsDisplay = (props) => {
  // ...
};
```

#### State Management
```typescript
// ✅ Good: Clear state structure
const [currentTest, setCurrentTest] = useState<TestResult | null>(null);
const [isLoading, setIsLoading] = useState<boolean>(false);

// ✅ Good: Custom hook for complex logic
const useTestExecution = (testId: string) => {
  const [progress, setProgress] = useState(0);
  const [status, setStatus] = useState<TestStatus>('idle');
  // ...
};
```

### Adding New Features

#### 1. Define Types
```typescript
// src/types/index.ts
export interface NewFeature {
  id: string;
  name: string;
  configuration: FeatureConfig;
}
```

#### 2. Create Service Method
```typescript
// src/services/AuthenticatedTestService.ts
async analyzeNewFeature(config: FeatureConfig): Promise<FeatureResult> {
  // Implementation
}
```

#### 3. Build UI Component
```typescript
// src/components/NewFeatureComponent.tsx
const NewFeatureComponent: React.FC<Props> = ({ ... }) => {
  return (
    <div className="bg-white rounded-xl shadow-lg p-6">
      {/* Component content */}
    </div>
  );
};
```

#### 4. Integrate with Main App
```typescript
// src/App.tsx
import { NewFeatureComponent } from './components/NewFeatureComponent';

// Add to main render
<NewFeatureComponent {...props} />
```

### Testing Strategy

#### Component Testing
```typescript
// Use React Testing Library
import { render, screen, fireEvent } from '@testing-library/react';

test('should start test when button clicked', () => {
  render(<TestConfigurationForm onStartTest={mockFn} />);
  fireEvent.click(screen.getByText('Start Test'));
  expect(mockFn).toHaveBeenCalled();
});
```

#### Service Testing
```typescript
// Test authentication service
test('should inject Memberstack token correctly', async () => {
  const service = AuthenticatedTestService.getInstance();
  const result = await service.injectMemberstackToken(config);
  expect(result.injectionSuccess).toBe(true);
});
```

---

## API Reference

### TestConfiguration Interface

```typescript
interface TestConfiguration {
  targetUrl: string;                    // URL to test
  authMethod: AuthMethod;               // Authentication method
  authToken: string;                    // Token value
  tokenName?: string;                   // Token identifier
  waitForSelector?: string;             // Element to wait for
  testScope: 'full-page' | 'api-only' | 'assets-only';
  includeScreenshot: boolean;           // Capture screenshots
  performanceThresholds: {              // Performance benchmarks
    ttfb: number;
    fcp: number;
    lcp: number;
    apiResponse: number;
  };
}
```

### TestResult Interface

```typescript
interface TestResult {
  id: string;                          // Unique test identifier
  timestamp: Date;                     // Test execution time
  configuration: TestConfiguration;    // Test settings
  authentication: AuthenticationDetails;
  performance: PerformanceMetrics;
  networkRequests: NetworkRequest[];
  apiCalls: ApiCall[];
  assets: AssetAnalysis;
  security: SecurityAnalysis;
  screenshot?: string;                 // Base64 screenshot
  status: 'running' | 'completed' | 'failed';
  duration: number;                    // Test duration in ms
  recommendations: Recommendation[];
  waterfallData: WaterfallData;
}
```

### Service Methods

#### AuthenticatedTestService

```typescript
class AuthenticatedTestService {
  // Start a new authenticated test
  async startTest(config: TestConfiguration): Promise<string>
  
  // Get test result by ID
  getTestResult(testId: string): TestResult | null
  
  // Get all active tests
  getActiveTests(): TestResult[]
  
  // Cancel running test
  cancelTest(testId: string): void
}
```

#### PerformanceTestService

```typescript
class PerformanceTestService {
  // Generate comprehensive performance analysis
  async analyzePerformance(config: TestConfiguration): Promise<PerformanceMetrics>
  
  // Create optimization recommendations
  generateRecommendations(metrics: PerformanceMetrics): Recommendation[]
  
  // Export test results
  exportResults(testResult: TestResult, format: 'json' | 'pdf' | 'html'): Blob
}
```

---

## Configuration

### Environment Variables

Create a `.env` file for local development:

```bash
# API Configuration
VITE_API_BASE_URL=http://localhost:3000
VITE_API_TIMEOUT=30000

# Feature Flags
VITE_ENABLE_SCREENSHOTS=true
VITE_ENABLE_SECURITY_SCAN=true
VITE_ENABLE_MEMBERSTACK_DEBUG=false

# Performance Thresholds
VITE_DEFAULT_TTFB_THRESHOLD=500
VITE_DEFAULT_FCP_THRESHOLD=1500
VITE_DEFAULT_LCP_THRESHOLD=2500
```

### Build Configuration

#### Development Build
```bash
npm run dev          # Start dev server
npm run dev:debug    # Start with debug logging
npm run dev:https    # Start with HTTPS
```

#### Production Build
```bash
npm run build        # Standard production build
npm run build:analyze # Build with bundle analysis
npm run preview      # Preview production build
```

### Performance Thresholds

Default performance benchmarks:

```typescript
const DEFAULT_THRESHOLDS = {
  ttfb: 500,           // Time to First Byte
  fcp: 1500,           // First Contentful Paint
  lcp: 2500,           // Largest Contentful Paint
  fid: 100,            // First Input Delay
  cls: 0.1,            // Cumulative Layout Shift
  apiResponse: 300     // API Response Time
};
```

### Memberstack Configuration

```typescript
const MEMBERSTACK_CONFIG = {
  scriptLoadTimeout: 5000,      // Max time to wait for Memberstack
  tokenRefreshInterval: 300000, // Token refresh interval
  gatedContentSelector: '[data-ms-content="protected"]',
  authCheckInterval: 1000       // Authentication status check interval
};
```

---

## Testing Methodologies

### Authentication Testing Strategies

#### 1. Token Injection Testing
```typescript
// Test token injection before page load
const testTokenInjection = async (config: TestConfiguration) => {
  const injectionResult = await injectAuthToken(config);
  assert(injectionResult.success, 'Token injection failed');
  assert(injectionResult.tokenPresent, 'Token not found after injection');
};
```

#### 2. Gated Content Verification
```typescript
// Verify protected content becomes visible
const testGatedContent = async (testResult: TestResult) => {
  const { gatedContentLoaded, gatedContentVisible } = testResult.performance.loadingMetrics;
  assert(gatedContentLoaded, 'Gated content did not load');
  assert(gatedContentVisible < 5000, 'Gated content took too long to appear');
};
```

#### 3. API Authentication Testing
```typescript
// Test authenticated API calls
const testApiAuthentication = async (apiCalls: ApiCall[]) => {
  const authenticatedCalls = apiCalls.filter(call => call.isAuthenticated);
  assert(authenticatedCalls.length > 0, 'No authenticated API calls found');
  
  authenticatedCalls.forEach(call => {
    assert(call.tokenUsed, `API call ${call.endpoint} did not use auth token`);
    assert(call.status < 400, `Authenticated call ${call.endpoint} failed`);
  });
};
```

### Performance Testing Patterns

#### 1. Core Web Vitals Validation
```typescript
const validateCoreWebVitals = (metrics: PerformanceMetrics) => {
  const { fcp, lcp, fid, cls, ttfb } = metrics.coreWebVitals;
  
  return {
    fcp: { value: fcp, status: fcp < 1800 ? 'good' : fcp < 3000 ? 'needs-improvement' : 'poor' },
    lcp: { value: lcp, status: lcp < 2500 ? 'good' : lcp < 4000 ? 'needs-improvement' : 'poor' },
    fid: { value: fid, status: fid < 100 ? 'good' : fid < 300 ? 'needs-improvement' : 'poor' },
    cls: { value: cls, status: cls < 0.1 ? 'good' : cls < 0.25 ? 'needs-improvement' : 'poor' },
    ttfb: { value: ttfb, status: ttfb < 800 ? 'good' : ttfb < 1800 ? 'needs-improvement' : 'poor' }
  };
};
```

#### 2. API Performance Analysis
```typescript
const analyzeApiPerformance = (apiCalls: ApiCall[]) => {
  const totalCalls = apiCalls.length;
  const averageResponseTime = apiCalls.reduce((sum, call) => sum + call.duration, 0) / totalCalls;
  const slowestCall = apiCalls.reduce((slowest, call) => 
    call.duration > slowest.duration ? call : slowest
  );
  const failedCalls = apiCalls.filter(call => call.failed).length;
  
  return {
    totalCalls,
    averageResponseTime,
    slowestCall,
    failureRate: failedCalls / totalCalls,
    recommendations: generateApiRecommendations(apiCalls)
  };
};
```

### Security Testing Approaches

#### 1. Token Exposure Detection
```typescript
const scanForTokenExposure = (networkRequests: NetworkRequest[]) => {
  const exposureRisks = [];
  
  networkRequests.forEach(request => {
    // Check for tokens in URL parameters
    if (request.url.includes('token=') || request.url.includes('auth=')) {
      exposureRisks.push({
        type: 'url_parameter',
        request: request.url,
        risk: 'high'
      });
    }
    
    // Check for tokens in request headers logged to console
    if (request.headers.request['Authorization']?.includes('Bearer')) {
      exposureRisks.push({
        type: 'auth_header',
        request: request.url,
        risk: 'medium'
      });
    }
  });
  
  return exposureRisks;
};
```

#### 2. Security Headers Analysis
```typescript
const analyzeSecurityHeaders = (response: Response) => {
  const requiredHeaders = [
    'X-Frame-Options',
    'X-Content-Type-Options',
    'X-XSS-Protection',
    'Strict-Transport-Security',
    'Content-Security-Policy'
  ];
  
  return requiredHeaders.map(header => ({
    name: header,
    present: response.headers.has(header),
    value: response.headers.get(header),
    recommendation: getHeaderRecommendation(header),
    severity: getHeaderSeverity(header)
  }));
};
```

---

## Troubleshooting

### Common Issues

#### Authentication Problems

**Issue**: Token injection fails
```
Error: Authentication token injection failed
```

**Solutions**:
1. Verify token format and validity
2. Check token expiration
3. Ensure correct authentication method selected
4. Validate target URL accessibility

**Issue**: Gated content not loading
```
Warning: Gated content not visible after authentication
```

**Solutions**:
1. Check `waitForSelector` configuration
2. Verify Memberstack script loading
3. Increase timeout values
4. Test token manually in browser

#### Performance Testing Issues

**Issue**: Network requests timing out
```
Error: Network request timeout after 30000ms
```

**Solutions**:
1. Increase timeout threshold
2. Check network connectivity
3. Verify target server availability
4. Test with simpler page first

**Issue**: Inconsistent performance results
```
Warning: High variance in performance metrics
```

**Solutions**:
1. Run multiple test iterations
2. Clear browser cache between tests
3. Test at different times of day
4. Check for background processes

#### Configuration Problems

**Issue**: Invalid test configuration
```
Error: Test configuration validation failed
```

**Solutions**:
1. Verify all required fields completed
2. Check URL format (include https://)
3. Validate authentication token format
4. Review performance thresholds

### Debug Mode

Enable debug logging for detailed troubleshooting:

```typescript
// Enable debug mode
localStorage.setItem('authperf_debug', 'true');

// View debug logs
console.log('AuthPerf Debug Logs:', getDebugLogs());
```

### Performance Optimization

#### For Large Applications
```typescript
const LARGE_APP_CONFIG = {
  testScope: 'api-only',           // Focus on API performance
  includeScreenshot: false,        // Disable screenshots
  performanceThresholds: {
    ttfb: 1000,                    // Relaxed thresholds
    fcp: 3000,
    lcp: 5000,
    apiResponse: 500
  }
};
```

#### For API-Heavy Applications
```typescript
const API_FOCUSED_CONFIG = {
  testScope: 'api-only',
  authMethod: 'bearer',
  waitForSelector: null,           // Skip DOM waiting
  apiTimeout: 10000               // Extended API timeout
};
```

---

## Contributing

### Getting Started

1. **Fork the repository**
2. **Create feature branch**: `git checkout -b feature/new-feature`
3. **Follow development guidelines** (see Architecture section)
4. **Write tests** for new functionality
5. **Update documentation** as needed
6. **Submit pull request**

### Development Workflow

```bash
# Setup development environment
npm install
npm run dev

# Run linting
npm run lint
npm run lint:fix

# Run tests
npm test
npm run test:coverage

# Build and verify
npm run build
npm run preview
```

### Code Review Checklist

- [ ] TypeScript types properly defined
- [ ] React components follow best practices
- [ ] Performance impact considered
- [ ] Security implications reviewed
- [ ] Tests written and passing
- [ ] Documentation updated
- [ ] Accessibility guidelines followed

### Pull Request Template

```markdown
## Description
Brief description of changes

## Type of Change
- [ ] Bug fix
- [ ] New feature
- [ ] Breaking change
- [ ] Documentation update

## Testing
- [ ] Manual testing completed
- [ ] Unit tests added/updated
- [ ] Integration tests verified

## Checklist
- [ ] Code follows style guidelines
- [ ] Self-review completed
- [ ] Tests pass
- [ ] Documentation updated
```

---

## Support & Resources

### Community
- **GitHub Issues**: Report bugs and request features
- **Discussions**: Community Q&A and feature discussions
- **Wiki**: Comprehensive documentation and guides

### Documentation
- **API Reference**: Complete interface documentation
- **Examples**: Sample configurations and use cases
- **Best Practices**: Performance and security guidelines

### Contact
- **Team**: Workshore Development Team
- **Email**: [Contact information]
- **Website**: [Project website]

---

*This wiki is maintained by the Workshore team and the AuthPerf Pro community. Contributions and improvements are welcome!*