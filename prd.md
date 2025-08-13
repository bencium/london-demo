# Product Requirements Document: Marketing Content Creator MVP

## Mission Statement
AI-powered tool that generates high-quality marketing content in seconds, not hours.

## Success Indicators
- Content generation time: <30 seconds per asset
- User satisfaction: 80%+ content used without major edits
- Usage frequency: 3+ generations per user per week

## User Experience Qualities
**Fast** • **Intuitive** • **Professional**

## Problem Statement
Marketing teams spend 60-80% of their time creating content variations (social posts, ad copy, email subject lines) instead of strategy and optimization.

## Target User
Marketing professionals and small business owners who need consistent, on-brand content but lack dedicated copywriting resources.

## Core Features

### 1. Content Generator
**What:** Input brief + brand context → multiple content variations
**Why:** Eliminates blank page syndrome and provides options
**Success:** User finds 1+ usable option in every generation

### 2. Brand Voice Memory
**What:** Learns and maintains consistent tone/style per user
**Why:** Ensures content feels authentic and on-brand
**Success:** 90% of users say generated content "sounds like them"

### 3. Multi-Format Output
**What:** Same input generates social posts, email copy, ad headlines
**Why:** Maximizes content utility across channels
**Success:** Users repurpose 70%+ of generated content

## Essential User Journey
1. **Setup:** Upload 2-3 existing content samples for voice training
2. **Generate:** Enter campaign brief (product, audience, goal)
3. **Select:** Choose from 5-8 variations per format
4. **Export:** Copy directly or export to preferred tools

## Technical Approach
- Next.js frontend with Supabase backend
- OpenAI/Anthropic API for content generation
- Vector embeddings for brand voice consistency
- Simple prompt engineering (no complex RAG initially)

## MVP Constraints
- Single user accounts (no teams)
- 3 content formats: social, email, ads
- Basic brand voice (no advanced customization)
- 50 generations per month limit

## Validation Metrics
- Time to first successful generation: <5 minutes
- Content approval rate: >60%
- User retention: >40% weekly active after month 1