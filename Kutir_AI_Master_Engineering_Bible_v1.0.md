
# KUTIR AI MANAGER
# MASTER ENGINEERING BIBLE v1.0

## Purpose
This document is the single source of truth for the Kutir AI Manager project.

Mission:
Transform vendor product data into marketplace-ready listing packages while maintaining strict product accuracy and mandatory human approval.

==================================================================
SECTION 1 – CORE PHILOSOPHY
==================================================================

1. Human approval is mandatory.
2. AI assists, human decides.
3. When confident → proceed.
4. When uncertain → ask user.
5. Never guess.
6. Product accuracy is more important than speed.
7. Product accuracy is more important than visual beauty.
8. Overrides never train the system.
9. One product = one source of truth.
10. Vendor images are preserved forever.

==================================================================
SECTION 2 – VERSION ROADMAP
==================================================================

V1.0
- Product Intake
- Product Analyzer
- Image Generation
- Quality Inspector
- SEO Generator
- Approval Dashboard
- Ready-To-Upload Package

V1.1
- Multi-AI image engines

V1.2
- Social content generation

V2.0
- Marketplace integrations

V2.1
- Social posting

V2.2
- Profit dashboard

V3.0
- Business operating system

==================================================================
SECTION 3 – FOLDER STRUCTURE
==================================================================

KutirAI/

Vendors/
Processing/
Ready_To_Upload/
Approved/
Failed/
Database/
Logs/
Backup/

Vendor Example:

Vendors/
  Rishabh/
    Incoming/

User drops:

Incoming/
  1/
     images
     product.txt

AI creates:

RIS-P0001

Moves files into processing structure.

==================================================================
SECTION 4 – SKU RULES
==================================================================

Format:

RIS-P0001

Rules:

- Vendor code + product number
- Never includes price
- Never changes

==================================================================
SECTION 5 – PRODUCT FOLDER STRUCTURE
==================================================================

RIS-P0001/

Vendor_Images/
AI_Images/
SEO/
Social/
Reports/

product.txt
vendor_info.txt

==================================================================
SECTION 6 – DATABASE TABLES
==================================================================

vendors
products
product_files
seo_data
social_content
image_jobs
failures
listings
size_charts
brand_presets
platform_profiles

==================================================================
SECTION 7 – PRODUCT ANALYZER
==================================================================

Input:

- Vendor Images
- product.txt

Output:

Product Blueprint

Blueprint Fields:

SKU
Vendor
Category
Subcategory
Occasion
Premium Tier
Primary Color
Secondary Color
Accent Color
Fabric
Pattern
Embroidery
Neckline
Sleeve
Length
Border
Back Neck
Dupatta
Tassels
Sizes
Price

Rules:

Vendor information is primary.
Images verify.
Online research may assist.
If confidence low → ask user.

==================================================================
SECTION 8 – CATEGORY HANDLING
==================================================================

Unknown category:

Pause.

Ask user.

Create rule.

Never guess.

==================================================================
SECTION 9 – PRODUCT VARIANTS
==================================================================

Same design
Different colors

=

One listing
Multiple color variants

Colors usually appear in:
- Description
- Variations

==================================================================
SECTION 10 – BRAND PRESETS
==================================================================

Default Model
Default Background
Photography Style
Watermark Profile

User controls all presets.

==================================================================
SECTION 11 – PLATFORM PROFILES
==================================================================

Etsy:
KUTIR CLOTHINGS

Website:
Blank

Azrakh:
AZRAKH

==================================================================
SECTION 12 – IMAGE GENERATION
==================================================================

Generate:

Hero
Model
Lifestyle
Pinterest
Instagram
Story
Closeup
Fabric
Hanger

Rules:

Same garment.
Same embroidery.
Same neckline.
Same color.
Same length.

==================================================================
SECTION 13 – HANGER IMAGE RULE
==================================================================

May include color label.

Example:

Mustard Yellow

Other image types remain clean.

==================================================================
SECTION 14 – QUALITY INSPECTOR
==================================================================

Inputs:

Vendor Images
product.txt
Blueprint

Critical Features:

Color
Embroidery
Neckline
Sleeve
Back Neck
Border
Fabric Pattern
Dupatta
Length

==================================================================
SECTION 15 – QUALITY SCORING
==================================================================

Every critical feature:

90+

individually.

No overall score logic.

Example:

Color 99
Embroidery 89

Result:

FAIL

==================================================================
SECTION 16 – RETRY ENGINE
==================================================================

If score below 90:

Regenerate failed image only.

Not all images.

Retry.

Reinspect.

Repeat.

==================================================================
SECTION 17 – FAILURE RECOVERY
==================================================================

Failure Types:

Missing Information
Category Conflict
Generation Failure
Quality Failure
Unknown Category

System explains failure.

Provides recovery options.

==================================================================
SECTION 18 – OVERRIDE RULES
==================================================================

User may override.

Override:

Does not train AI.
Does not lower thresholds.
Does not affect future products.

Override is logged only.

==================================================================
SECTION 19 – SEO ENGINE
==================================================================

Version 1:

Etsy
Google

Generate:

Title
Description
Tags
Meta Title
Meta Description
SEO Image Names

==================================================================
SECTION 20 – SEO IMAGE NAMING
==================================================================

Example:

womens-floral-cotton-anarkali-model-shot.jpg

Never:

image1.jpg

==================================================================
SECTION 21 – SIZE CHART SYSTEM
==================================================================

Reusable library.

Examples:

Anarkali
Kurta Set
Bedsheet
Kids Wear
Cushion Cover

Unknown:

Ask user.

==================================================================
SECTION 22 – DASHBOARD
==================================================================

New
Processing
Ready
Failed
Approved
Listed

==================================================================
SECTION 23 – APPROVAL SCREEN
==================================================================

Every AI output gets:

Edit
Save
Regenerate
History

Applies to:

Titles
Descriptions
Tags
Captions
Metadata

==================================================================
SECTION 24 – APPROVAL WORKFLOW
==================================================================

Review

Edit

Regenerate

Approve

Batch Approve

==================================================================
SECTION 25 – FAILED IMAGE RETENTION
==================================================================

Keep failed images temporarily.

Ask user before deletion.

==================================================================
SECTION 26 – BACKUPS
==================================================================

Daily backup.

Store:

Database
Settings
Blueprints
Size Charts
Platform Profiles

==================================================================
SECTION 27 – CLAUDE DEVELOPMENT RULES
==================================================================

One chat = one module.

Never redesign architecture during coding.

Maintain:

Specification
Project Memory
Development Log

Never ask Claude to build the entire system.

Test each module before next module.

Freeze completed modules.

==================================================================
SECTION 28 – MODULE ORDER
==================================================================

1. Folder Monitor
2. Database
3. Product Intake
4. Dashboard Skeleton
5. Product Analyzer
6. Category Engine
7. Size Chart Engine
8. SEO Engine
9. Image Engine
10. Quality Inspector
11. Approval System

==================================================================
SECTION 29 – SUCCESS DEFINITION
==================================================================

User drops:

Images
product.txt

System produces:

Verified Images
Verified SEO
Size Chart
Ready-To-Upload Package

Human reviews.

Human approves.

Mission accomplished.
