# LinkedIn + Canva Auto-Generation Pipeline

## Agent Instructions
Read both skill files before doing anything:
- canva-linkedin-agent/skills/linkedin-post/SKILL.md
- canva-linkedin-agent/skills/canva-design/SKILL.md
The Canva MCP server is already connected. Use it directly.

## Execute in This Order

STEP A — Write the LinkedIn Post
Using the LinkedIn Post Skill, write a post about the given topic.
The post MUST describe this full process inside the post itself:
  1. How the Canva MCP server was connected to Antigravity
  2. How two specialized skills were created (LinkedIn Post + Design)
  3. How those skills were used to auto-generate content + design together
Run the validation checklist before outputting.

STEP B — Extract Design Parameters
From the post, extract:
- Headline: max 8 words (from the hook)
- Sub-headline: max 15 words (from the takeaway)
- Post tone: energetic / reflective / educational / bold
- Design type: based on the Design Type table in the design skill

STEP C — Build the Canva Design via MCP
1. Search Canva templates matching the post type
2. Select best matching template
3. Apply brand colors from the design skill
4. Insert extracted headline + sub-headline
5. Export as PNG

STEP D — Return Everything
1. The complete LinkedIn post (copy-paste ready)
2. The Canva design link or exported file
3. A 3-line summary of design decisions made
