
# Kutir AI Manager V1 - Master Architecture & Locked Decisions

## Project Goal
Build a desktop AI assistant that converts vendor product data into marketplace-ready listing packages with human approval before publishing.

Core flow:

Vendor Product → Product Analysis → Image Generation → Quality Inspection → SEO Generation → Human Review → Ready-To-Upload Package

---

# Version 1 Scope (Locked)

Included:
- Vendor intake
- SKU generation
- Product analyzer
- Image generation
- Quality inspector
- SEO generation
- SEO image naming
- Size chart system
- Dashboard
- Human review
- Approval workflow
- Ready-to-upload package

Excluded (Version 2):
- Direct Etsy/Amazon/eBay publishing
- Social media auto-posting
- Profit dashboard
- Advanced analytics
- AI learning from overrides
- Multi-AI engine support

---

# Folder Structure

KutirAI/
- Vendors/
  - VendorName/
    - Incoming/
- Processing/
- Ready_To_Upload/
- Approved/
- Failed/
- Database/
- Logs/
- Backup/

Rule:
One Product = One Temporary Folder inside Incoming.

Example:

Rishabh/Incoming/1/

contains:
- images
- product.txt

AI creates:
RIS-P0001

Then MOVES files to Processing/RIS-P0001

Temporary folder is archived then removed later.

---

# SKU System

Format:

VENDORCODE-P0001

Examples:

RIS-P0001
RIS-P0002

Rules:
- Price never part of SKU
- SKU never changes

---

# Product Folder Structure

RIS-P0001/
- Vendor_Images/
- AI_Images/
- SEO/
- Social/
- Reports/
- product.txt
- vendor_info.txt

Vendor images are always preserved.

---

# Product Input

User places:
- Images
- product.txt

into vendor Incoming folder.

Vendor text format is NOT standardized.

AI must parse free-form WhatsApp-style descriptions.

AI extracts:
- Fabric
- Work
- Sizes
- Lengths
- Price
- Category
- Colors
- Etc.

---

# Product Analyzer (Locked)

Input:
- Vendor images
- product.txt

Output:
Product Blueprint

Fields:
- Category
- Subcategory
- Occasion
- Premium Tier
- Primary Color
- Secondary Color
- Accent Color
- Fabric
- Pattern
- Embroidery
- Neckline
- Sleeve
- Length
- Border
- Back Neck
- Dupatta
- Tassels

Rules:
- Vendor information is primary
- Images verify vendor information
- Online comparison may assist decisions
- If confidence is low, ASK USER
- Never guess

New category:
Pause and ask user.

---

# Product Variants

Locked:

Same design + multiple colors

=

One listing
Multiple color variants

Color should generally be handled in:
- Description
- Variations

not primarily in title.

---

# Brand Consistency System

Global presets:

- Preferred model
- Preferred background
- Photography style
- Watermark profile

If approved:

Same model/background used for future products until manually changed.

---

# Platform Profiles

Examples:

Etsy:
- KUTIR CLOTHINGS watermark

Website:
- No watermark

Azrakh:
- AZRAKH watermark

Watermark selected by platform profile.

---

# Image Generation (Locked)

Generate:

- Hero
- Model
- Lifestyle
- Pinterest
- Instagram
- Story
- Closeup
- Fabric
- Hanger

Rules:
- Same garment across all images
- Same embroidery
- Same neckline
- Same color
- Same design

Hanger image may include color name at bottom.

---

# Quality Inspector (Locked)

Uses:
- Vendor images
- product.txt
- Product blueprint

Critical features:

- Color
- Embroidery
- Neckline
- Sleeve
- Back Neck
- Border
- Fabric Pattern
- Dupatta
- Length

Every feature must independently score 90+.

No overall-score approval.

Example:

Color = 98
Embroidery = 89

Result:
FAIL

---

# Retry Logic

If feature <90:

Regenerate only failed image.

Not all images.

Retry workflow:

Attempt → Inspect → Retry

Only failed image regenerated.

---

# Failure Logic

Product does NOT fail immediately.

AI retries.

Only after all allowed attempts fail does product move to Failed.

User can:
- Retry
- Override
- Regenerate
- Manually review

---

# Override Rules

User may approve failed product.

But:

Override NEVER:
- changes thresholds
- trains AI
- lowers standards
- affects future products

Overrides are logged only.

---

# Human Review Screen

Every AI-generated field gets:

- Edit
- Save
- Regenerate
- History

Applies to:
- Titles
- Descriptions
- Tags
- Captions
- Metadata

---

# SEO Engine

Version 1:

- Etsy SEO
- Google SEO

Generates:
- Title
- Description
- Tags
- Meta Title
- Meta Description
- SEO image names

Platform limits must be respected.

---

# SEO Image Naming

AI-generated images must be saved with SEO-friendly names.

Example:

womens-floral-cotton-anarkali-model-shot.jpg

Never:
image1.jpg

---

# Size Chart System

Reusable library.

Examples:
- Anarkali
- Kurta Set
- Bedsheet
- Cushion Cover
- Kids Wear

Unknown category:
Ask user.

AI remembers category rules.

---

# Dashboard

Sections:

- New
- Processing
- Ready For Approval
- Failed
- Approved
- Listed

---

# Approval Workflow

Review product.

User may:
- Edit text
- Regenerate text
- Regenerate images
- Add notes

After review:

Select multiple products and batch approve.

---

# Failed Images

Keep failed images temporarily.

After retention period:

Ask user whether to delete.

Never auto-delete important failed work immediately.

---

# Backups

Daily backups.

Include:
- Database
- Settings
- Blueprints
- Size charts
- Platform profiles

Stored in Backup folder.

---

# Core Philosophy

When confident:
Proceed

When uncertain:
Ask User

Never Guess

---

# Claude Development Rules

1. One Claude chat = One module
2. Never redesign architecture during coding
3. Maintain:
   - Specification file
   - Project memory file
   - Development log
4. Never ask Claude to build entire project
5. Test each module before next module
6. Freeze completed modules
7. Human approval remains mandatory
8. Version 1 scope is frozen

---

# Current Mission

Build Version 1 only:

Product In
→ Analysis
→ Images
→ Quality Check
→ SEO
→ Human Review
→ Ready-To-Upload Package

Nothing else.
