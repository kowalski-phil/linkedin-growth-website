# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a LinkedIn Growth Consultancy Website project focused on authentic, peer-to-peer LinkedIn growth expertise. The core positioning is "I'm just a few steps ahead" - focusing on real-time, tangible guidance rather than theoretical frameworks.

## Planned Technology Stack

**Frontend Framework**: Next.js 14 (App Router)
- Styling: Tailwind CSS
- Animations: Framer Motion
- Performance: Sub-2-second load times target

**Backend & CMS**: Sanity.io or Contentful (to be decided)
- For client case studies, blog posts, testimonials

**Hosting**: Vercel
- Seamless Next.js integration, global CDN

**Analytics**:
- Google Analytics 4
- Hotjar for user behavior analysis
- A/B testing with Vercel Edge Functions

## Planned Project Structure

```
/
├── app/
│   ├── layout.tsx
│   ├── page.tsx (Homepage)
│   ├── about/
│   ├── services/
│   │   ├── profile-optimization/
│   │   ├── competitor-research/
│   │   └── content-strategy/
│   ├── case-studies/
│   ├── resources/
│   └── contact/
├── components/
│   ├── ui/ (reusable components)
│   ├── sections/ (page sections)
│   └── forms/ (contact forms, assessments)
├── lib/
│   ├── utils.ts
│   ├── analytics.ts
│   └── api-clients.ts
└── public/
    ├── images/
    └── icons/
```

## Key Features to Implement

1. **Interactive ROI Calculator**
   - Input: current_followers, target_followers, avg_deal_size
   - Output: projected_revenue_increase, timeline_estimate

2. **Real-Time Social Proof**
   - Live counter of followers gained by clients
   - Recent testimonial carousel
   - Current client growth dashboard

3. **Profile Optimization Form** (Primary conversion mechanism)
   - Two-column layout (desktop) / single column (mobile)
   - Required fields: First Name, Last Name, LinkedIn URL, Current Goal, Email
   - Optional: Phone Number
   - Custom validation for LinkedIn URLs

4. **Personalized Assessment Tool**
   - LinkedIn profile audit questionnaire
   - Automated recommendations
   - Lead generation mechanism

## Design System

**Primary Colors:**
- Primary Blue: `#0077B5` (LinkedIn's blue)
- Warm Accent: `#FF6B35` (Trust-building orange)
- Success Green: `#00A86B` (Growth/results)
- Neutral Dark: `#2D3748` (Professional text)
- Light Background: `#F7FAFC` (Clean, spacious feel)

**Typography:**
- Headlines: Inter or Poppins
- Body Text: System fonts
- Accent Text: Righteous or similar

## Core Components to Build

**HeroSection Component:**
```tsx
<HeroSection
  headline="I'm just a few steps ahead on LinkedIn"
  subheadline="Skip the guesswork..."
  ctaText="See How I Can Help You"
  backgroundVideo="/hero-video.mp4"
  testimonialSnippet="Sarah grew from 500 to 5,000 connections in 4 months"
/>
```

**BeforeAfterCarousel Component:**
```tsx
<BeforeAfterCarousel
  cases={clientTransformations}
  metrics={["followers", "engagement", "leads"]}
  autoplay={true}
  interval={5000}
/>
```

**ProfileOptimizationForm Component:**
```tsx
<ProfileOptimizationForm
  onSubmit={handleFormSubmission}
  validationRules={formValidation}
  styling={{
    theme: 'professional',
    accentColor: '#FF6B35',
    borderRadius: '16px'
  }}
  analytics={{
    trackFieldFocus: true,
    trackAbandonmentPoints: true,
    submitEventName: 'profile_optimization_form_submit'
  }}
/>
```

## Development Commands

*Note: Commands will be added once the project is initialized with package.json*

Expected commands after setup:
- `npm run dev` - Start development server
- `npm run build` - Build for production
- `npm run lint` - Run ESLint
- `npm run typecheck` - Run TypeScript checks

## Content Strategy Focus

- Authenticity over authority positioning
- Real-time results and live case studies
- Tangible action plans and templates
- Behind-the-scenes transparency
- "I'm just a few steps ahead" messaging

## Key Performance Targets

- Discovery Call Bookings: 20/month by month 3
- Service Conversion Rate: 40% discovery-to-client
- Website Conversion Rate: 3% visitor-to-lead
- Page load speed: <2 seconds
- Bounce rate: <40%

## Implementation Priority

1. **Phase 1**: Foundation (Homepage, About, Services)
2. **Phase 2**: Content & Credibility (Case studies, Blog, Resources)
3. **Phase 3**: Advanced Features (ROI calculator, Assessment tool)
4. **Phase 4**: Launch & Optimization (Analytics, A/B testing)

## Security & Best Practices

- Never commit secrets or API keys
- Follow LinkedIn's API terms of service for any integrations
- Implement proper form validation and spam protection
- Ensure GDPR compliance for email collection
- Use environment variables for all sensitive configurations