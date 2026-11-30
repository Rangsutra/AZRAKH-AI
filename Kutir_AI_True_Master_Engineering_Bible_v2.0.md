KUTIR AI MANAGER

TRUE MASTER ENGINEERING BIBLE v2.0

Vision

Kutir AI transforms raw vendor product data into marketplace-ready
assets. The Product Blueprint is the single source of truth.

End-to-End Workflow

Vendor Incoming → Intake → Product Analyzer → Product Blueprint → Prompt
Builder → AI Image Generation → Quality Inspector → Human Review → SEO →
Listing → Marketplace → Profit Tracking

Core Principles

-   Product Blueprint is the only downstream input.
-   One responsibility per module.
-   Human approval is final.
-   Version everything.
-   Lightweight architecture.

Module Overview

1.  Intake
2.  Product Analyzer
3.  Image Generation
4.  Quality Inspector
5.  SEO & Listing
6.  Human Approval

Intake Rules

-   Fingerprint before SKU.
-   Never waste SKU.
-   Missing description = FAIL.
-   Missing price = Needs_Attention.
-   Preserve vendor originals.
-   Archive after successful processing.

Vendor Image Philosophy

Vendor images are reference material only. Ignore watermarks, logos,
WhatsApp timestamps, QR codes, price labels, phone numbers, and
background clutter.

Watermark Policy

Watermarks never reduce confidence, fail a product, or trigger review.

Information Coverage

Levels: - Excellent - Good - Partial - Insufficient

Product Blueprint

Stores identity, SKU, vendor, components, category, attributes,
measurements, colours, fabrics, embellishments, confidence, evidence,
image map, SEO keywords, marketplace flags, and version metadata.

Generic Component System

Supports clothing, accessories and home décor without schema redesign.

Confidence

Independent confidence for every feature.

AI Evidence

Every extracted value stores evidence, source and confidence.

Versioning

Store Engineering Bible Version, Blueprint Version, Analyzer Version,
Dictionary Versions, Session ID, Timestamp and Duration.

Configuration

Versioned JSON dictionaries: - vendor_registry - category_library -
normalization_dict - fabric_dictionary - color_dictionary -
embellishment_dictionary - occasion_dictionary - component_dictionary -
platform_profiles - marketplace_rules - ai_profiles

Marketplace Philosophy

Marketplace logic stays outside the analyzer.

AI Provider Philosophy

Support ChatGPT, Gemini, future local models and future APIs.

Human Review

AI recommends. Human decides.

Failure Philosophy

Fail only for missing, corrupt or insufficient information. Never fail
because of cosmetic defects in vendor images.

Development Strategy

Working Packages: 1. Text Intelligence 2. Vision Intelligence 3.
Blueprint Engine

Coding Standards

-   SQLite WAL
-   Standard library preferred
-   Lightweight
-   Recoverable
-   Deterministic

Long-Term Goal

Desktop → Web → Android → iPhone → Commercial SaaS.
