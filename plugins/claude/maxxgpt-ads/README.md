# maxxgpt-ads

ชุดเครื่องมือวิเคราะห์และวางแผนโฆษณา Meta (Facebook/Instagram) ผ่าน MaxxGPT — รวม 24 skill เข้าเป็น plugin เดียว ติดตั้งทีเดียวใช้ได้ครบ
(กลุ่มวิเคราะห์ 15 ตัว + กลุ่มลงมือ 4 ตัวจาก 0.13.0 ใช้ข้อมูลบัญชีโฆษณาผ่าน MaxxGPT · กลุ่มวางแผน 5 ตัวของ MaxideaStudio ทำงานจากข้อมูลที่ผู้ใช้ให้มา)

## Skills

### วางแผนและครีเอทีฟ (MaxideaStudio) — เพิ่มใน 0.8.0

| Skill | ทำอะไร |
|-------|--------|
| `maxxgpt-business-analyzer` | **Business Analyzer** — วิเคราะห์ธุรกิจ กลุ่มลูกค้า คู่แข่ง แล้ววางแผน Facebook/Instagram Ads จากข้อความ ไฟล์ หรือลิงก์ธุรกิจ |
| `maxxgpt-video-breakdown` | **Video Breakdown** — แกะวิดีโอโฆษณาทีละฉาก — Hook · Marketing Logic · ข้อเสนอปรับปรุง · prompt สร้างวิดีโอ |
| `maxxgpt-image-breakdown` | **Image Breakdown** — แกะภาพโฆษณา — โครงภาพ · สี · ฟอนต์/เลย์เอาต์ · จุดแข็งจุดอ่อน · prompt สร้างภาพใหม่ |
| `maxxgpt-content-angle-ideas` | **Content Angle Ideas** — แตก Content Angle จาก Pain / Gain พร้อม Hook · Message · Format · Funnel · CTA |
| `maxxgpt-facebook-ads-library-analyzer` | **Facebook Ads Library Analyzer** — ส่องโฆษณาคู่แข่งจาก Meta Ads Library — Creative Angle · Pain/Gain · Offer · โฆษณาที่ควรศึกษาต่อ (ใช้ connector Meta Ads ถ้ามี) |

skill กลุ่มนี้ **ไม่เรียก MaxxGPT** (ชื่อขึ้นต้น `maxxgpt-` เหมือนกลุ่มวิเคราะห์ตั้งแต่ 0.11.0 แต่ไม่ต้องเชื่อม MaxxGPT) และไม่ได้ใช้กติกาถาม-ตอบแบบกลุ่มวิเคราะห์ (ไม่มีบล็อกบัญชี/รหัส error ของ V4)

### ดูผลโฆษณา — แยกสกิลตามหัวข้อ

| Skill | ทำอะไร |
|-------|--------|
| `maxxgpt-analysis-video-ads` | โฆษณาวิดีโอ — ยอดเล่น · ดูถึง 95% · อัตราดูจบ |
| `maxxgpt-analysis-post-engagement` | เอนเกจโพสต์ — เอนเกจ · อัตราเอนเกจ · คอมเมนต์/แชร์ |
| `maxxgpt-analysis-message` | ทักแชท/อินบ็อกซ์ — จำนวนแชท · ต้นทุนต่อแชท · อัตราปิดการขายจากแชท |
| `maxxgpt-analysis-purchase-meta` | ยอดซื้อผ่านพิกเซล Meta — ยอดซื้อ · มูลค่า · ROAS |
| `maxxgpt-analysis-purchase-cpas` | ยอดซื้อแบบแคตตาล็อก CPAS (collaborative ads) |
| `maxxgpt-analysis-leads` | ลูกค้ามุ่งหวัง — จำนวนลีด · ต้นทุนต่อลีด |
| `maxxgpt-performance-analysis` | **เมนูรวม 6 หัวข้อดูผล** — ใช้ตอนผู้ใช้ยังไม่ระบุว่าจะดูหัวข้อไหน |

### จัดอันดับโฆษณา (เกณฑ์ MaxideaStudio)

| Skill | ทำอะไร |
|-------|--------|
| `maxxgpt-rank-top-ads` | Top Rank — ตัวที่ทำได้ดี (เลือกวัดด้วย inbox / lead / purchase / ROAS) |
| `maxxgpt-rank-bottom-ads` | คัดแยกโฆษณาตามเป้าผลลัพธ์ที่เลือกเป็น 🔴 ควรปิด / 🟡 เฝ้าดู / 🟢 เก็บไว้ |
| `maxxgpt-rank-rising-stars` | ดาวรุ่ง — CTR สูงแต่ยอดแสดงผลยังน้อย |
| `maxxgpt-rank-audience-growth` | ยังขยายกลุ่มเป้าหมายได้อีก — CPM ถูก ความถี่ต่ำ |
| `maxxgpt-analyze-by-maxidea` | **เมนูรวม 4 หัวข้อจัดอันดับ** — ใช้ตอนผู้ใช้ยังไม่ระบุว่าจะดูมุมไหน |

### อื่น ๆ

| Skill | ทำอะไร |
|-------|--------|
| `maxxgpt-ad-metric-benchmark` | เทียบเมตริกแต่ละโฆษณา (CTR · Frequency · CPM · Engagement · Cost/result) กับค่ากลางของบัญชี แล้วตีระดับ High/Medium/Low |
| `maxxgpt-ad-spotlight` | โฆษณาแนะนำรายคืน — ควรปิด / ควรดัน / ครีเอทีฟเด่น แยกตามช่วงเวลา |
| `maxxgpt-export-report` | ส่งออกรายงานผลโฆษณาแบบดิบ |

### ลงมือจากข้อมูลจริง — เพิ่มใน 0.13.0

| Skill | ทำอะไร | tool ของ MaxxGPT ที่ต้องมี |
|-------|--------|---------------------------|
| `maxxgpt-ads-autopilot` | ช่วยคิดเกณฑ์และตั้งงาน **Ad Autopilot** (ปิด · เพิ่มงบ · คัดลอก) จากตัวเลขจริงของบัญชี บันทึกแบบ "ซ้อม" ก่อนเสมอ | `autopilot_*` |
| `maxxgpt-creative-fatigue` | หาโฆษณาที่ครีเอทีฟเริ่มล้า แล้วแนะนำรายตัว (อ่านอย่างเดียว) | `fatigue_report` · `get_delivery_status` |
| `maxxgpt-post-booster-idea` | จัดอันดับโพสต์ organic ด้วย Post Spotlight แล้ววางแผนบูสต์ (อ่านอย่างเดียว) | `post_spotlight_*` · `get_page_business` ถ้ามี |
| `maxxgpt-interest-finder` | เสนอ interest 5 ทางพร้อม id และขนาดกลุ่มจริงจาก Meta (อ่านอย่างเดียว) | `search_interest` · `suggest_interest` · `get_page_business` ถ้ามี |

> **สกิลวิเคราะห์ทุกตัวรับ `job_id` ได้** — ถ้ามี `job_id` ของงานที่รันไว้แล้ว สกิลจะดึงผลนั้นมาวิเคราะห์ทันที
> โดยไม่ยิงงานใหม่ (ประหยัดเวลา 1-5 นาทีต่อรอบ)

## Connectors ที่ต้องเปิดใช้

Plugin นี้ประกาศ connector 2 ตัวใน `.mcp.json` — ผูกให้อัตโนมัติตอนติดตั้ง ผู้ใช้แค่ล็อกอิน OAuth:

| Connector | URL | ใครใช้ | หมายเหตุ |
|-----------|-----|--------|----------|
| **MaxxGPT** (`maxxgpt`) | `https://mcp.maxxgpt.ai/mcp` | skill กลุ่มวิเคราะห์ 15 ตัว + กลุ่มลงมือ 4 ตัว | โดเมนเดิม `https://mcp-beta.maxxgpt.ai/mcp` ยังใช้แก้ขัดได้ แต่ควรย้ายมาโดเมนหลัก |
| **Meta Ads** (`meta-ads`) | `https://mcp.facebook.com/ads` | `maxxgpt-facebook-ads-library-analyzer` ตัวเดียว (tool `ads_library_search`) | เพิ่มใน 0.8.0 · เป็น connector ของ Meta เอง · ไม่ล็อกอินก็ยังใช้ skill อื่นได้ครบ |

> **หมายเหตุ:** skill กลุ่มวิเคราะห์ใช้ MaxxGPT ตัวเดียว ไม่แตะ Meta Ads / Google Drive (ตั้งแต่ 0.6.0) ·
> สิทธิ์ที่หน้าล็อกอินของ Meta ขอเป็นชุดที่ server ของ Meta กำหนด (รวมสิทธิ์จัดการโฆษณา) แม้ skill ในชุดนี้จะเรียกแค่ `ads_library_search` เพื่ออ่าน Ads Library ·
> skill วางแผนอีก 4 ตัวไม่ใช้ connector ·
> **แพ็กเกจฝั่ง ChatGPT ไม่มี `meta-ads`** (ตั้งแต่ 0.8.1) — ผู้ใช้ ChatGPT ต่อ Meta Ads ในบัญชีของตัวเอง ·
> **ChatGPT บนเว็บ** ใช้ปลั๊กอินที่มี MCP ไม่ได้ (ขึ้นป้าย Desktop only) → มี ZIP ชุดสกิลแยก `maxxgpt-ads-web-chatgpt.zip` ที่ไม่มี MCP
> + สกิล `maxxgpt-install` พาเพิ่ม MaxxGPT เป็น custom MCP server (ต้นฉบับ `skills/maxxgpt-ads-web/` · ดู `tools/plugin-marketplace/README.md`)

## การใช้งาน

แต่ละ skill trigger อัตโนมัติจากคำพูดผู้ใช้ (ดู trigger phrases ใน frontmatter ของแต่ละ `SKILL.md`) เช่น
- "ดูผลแอดหน่อย" (ไม่ระบุหัวข้อ) → `maxxgpt-performance-analysis` (เปิดเมนูให้เลือก)
- "ต้นทุนต่อแชทเดือนนี้เท่าไร" → `maxxgpt-analysis-message`
- "คลิปไหนคนดูจบ" → `maxxgpt-analysis-video-ads`
- "แอดตัวไหนควรปิด" → `maxxgpt-rank-bottom-ads`
- "ตัวไหนควรเพิ่มงบ" → `maxxgpt-rank-rising-stars`
- "เทียบเมตริกโฆษณา / benchmark" → `maxxgpt-ad-metric-benchmark`
- "โฆษณาแนะนำคืนนี้" → `maxxgpt-ad-spotlight`
- "หา interest" → `maxxgpt-interest-finder` (ในแชท) หรือแท็บ Interest Finder ของ **MaxxGPT Workspace** (ปลั๊กอิน `maxxgpt-artifact`)
- "อายุไหน เพศไหนคุ้ม" → แท็บ Audience Heatmap ของ MaxxGPT Workspace
- "ตั้งกฎ Autopilot" → `maxxgpt-ads-autopilot` · "ครีเอทีฟล้า" → `maxxgpt-creative-fatigue` · "โพสต์ไหนควรบูสต์" → `maxxgpt-post-booster-idea`

## เรื่องที่ตั้งใจไม่มีในชุดนี้

**ไม่มี skill กลุ่ม "สร้าง/ยิงแอด" เลย** — `maxxgpt-meta-ad` (ยิงแอดทีละตัวจาก Google Drive) ถอดออกตั้งแต่ 0.3.0
และ `maxxgpt-auto-creation-ads` (สร้างแอดอัตโนมัติตามตารางเวลา) ถอดออกที่ 0.6.0 ·
ทั้งคู่ไม่ได้ถูกลบทิ้ง ยังอยู่ที่ `skill/maxxgpt-meta-ad/` และ `skill/maxxgpt-auto-creation-ads/` ของ repo
(พร้อมไฟล์แพ็ก `.skill` แจกเดี่ยวได้) · ชุดนี้จึง **ไม่เขียนอะไรลงบัญชีโฆษณาโดยตรง** — ตัวเดียวที่บันทึกค่าได้คือ `maxxgpt-ads-autopilot` (0.13.0)
ซึ่งเขียนแค่ค่าตั้ง Ad Autopilot ใน MaxxGPT ผ่าน `autopilot_update_settings` · งานใหม่บันทึกแบบซ้อมก่อนเสมอ · ไม่เรียก `autopilot_execute`

**ไม่มี widget / การ์ด HTML** — ตั้งแต่ 0.6.0 ทุก skill ในชุดนี้ **ถามด้วยปุ่มตัวเลือกจาก tool `AskUserQuestion`**
แล้ว **ตอบเป็นข้อความ + ตาราง markdown** เท่านั้น · ทุก skill มี **กฎเหล็กห้ามสร้าง widget/ฟอร์ม HTML** เขียนไว้ชัด — เรียก `AskUserQuestion` ไม่ได้จริง ๆ ค่อยถามเป็นข้อความแบบเลขข้อ (ไฟล์ `assets/*.html` และ `references/widget-spec.md` ถูกถอดออก
แทนที่ด้วย `references/output-format.md` ที่กำหนดว่าถามอะไรบ้าง + ผลลัพธ์ต้องมีหน้าตายังไง)


**ไม่มีเกณฑ์ตัวเลขมาตรฐาน** (เช่น "CTR ควรเกินเท่าไร" / "ROAS เท่าไรถือว่าผ่าน") — เป็นการตัดสินใจของเจ้าของระบบ
ไม่ใช่ของที่ยังทำไม่เสร็จ เพราะค่าที่ "ดี" ขึ้นกับแต่ละบัญชี/ธุรกิจ/สินค้า ไม่มีสูตรกลาง ·
สกิลจึงอ่านผลด้วยการ **เทียบภายในชุดข้อมูลของบัญชีเอง** และถ้าอยากได้ระดับ High/Medium/Low จริง ๆ
ให้ใช้ `maxxgpt-ad-metric-benchmark` ซึ่งเทียบกับค่ากลางของบัญชีนั้น ๆ

## MaxxGPT V4 (0.7.0)

หลังบ้านของ `https://mcp.maxxgpt.ai/mcp` ย้ายจาก n8n มาเป็น V4 (monorepo นี้ · `apps/mcp` + `apps/worker`) — **URL · ชื่อ tool · รูปแบบผลลัพธ์ทุกตัวเหมือนเดิม** สิ่งที่เพิ่มและทุก skill รู้จักแล้วตั้งแต่ 0.7.0:

- **บัญชี/เพจเลือกได้ต่อครั้ง** — tool ที่ทำงานกับบัญชีโฆษณารับ `ad_account_id` / `page_id` แบบ optional (ยกเว้น `get_job` · `search_interest` · `suggest_interest`) · ไม่ส่ง = ใช้ที่เลือกในเว็บ · id ต้องมาจาก `list_ad_accounts` / `list_pages` · คำตอบแนบ `ad_account {id,name,source}` (ยกเว้น `get_job` · `get_dashboard_demographics` แนบตั้งแต่ MCP 1.23.2)
- **โควตาบัญชีและเพจต่อแพ็กเกจ** — `NO_AD_ACCOUNT` (428) + `reason: OVER_QUOTA` = ผู้ใช้ต้องไปเลือกบัญชี/เพจที่จะเก็บในเว็บก่อน · `SUBSCRIPTION_EXPIRED` (403) = แพ็กเกจหมดอายุ · `TRIAL_NOT_STARTED` (403 · QA #322) = สมัครแล้วยังไม่เริ่มทดลองฟรี (ยังไม่ผูกบัญชีโฆษณาในเว็บ) → บอกตาม `message` / `message_en` + `url` ไม่ใช่แพ็กเกจหมด · `NOT_ENTITLED` (403) = แพ็กเกจไม่รวมฟีเจอร์ (tool ที่ skill ชุดนี้ใช้ยังไม่มีตัวไหนตอบรหัสนี้)
- **งานผูกกับบัญชี** — `JOB_RUNNING_FOR_OTHER_ACCOUNT` · `JOB_NOT_FOUND` ถ้า `job_id` ไม่ใช่ของผู้ใช้นี้

## 0.8.0 — เพิ่มกลุ่มวางแผน

เพิ่ม skill ของ MaxideaStudio 5 ตัว (ตารางบนสุด) · เนื้อหาตามที่ทีมส่งมา แก้เฉพาะส่วน "ดาวน์โหลดจากลิงก์" ของ
`maxideastudio-image-breakdown` และตัวอย่างการใช้งานของ `maxideastudio-video-breakdown` ให้ไม่ผูกกับเครื่องใดเครื่องหนึ่ง
(ของเดิมสั่งเปิดเบราว์เซอร์แล้วบันทึกลง `/home/ubuntu/Downloads/`) · skill กลุ่มวิเคราะห์ 17 ตัวไม่เปลี่ยน

## 0.8.1 — Meta Ads เฉพาะฝั่ง Claude

แพ็กเกจฝั่ง ChatGPT ถอด `meta-ads` ออกจาก `.mcp.json` — ChatGPT desktop ล็อกอินกับ `https://mcp.facebook.com/ads` ผ่านปลั๊กอินไม่ได้
(Meta ไม่รับการลงทะเบียนจากแอปบนเครื่อง) ผู้ใช้เห็นปุ่ม Authenticate ที่กดแล้ว error · ฝั่ง Claude ยังประกาศไว้ตามเดิม · เนื้อหา skill ไม่เปลี่ยน

## 0.8.2 — อัตราการซื้อในแผนที่ความร้อน

`maxxgpt-audience-heatmap`: ช่อง "อัตราการซื้อ" ในรายละเอียดของแต่ละช่องแสดงสูงเกินจริง 1,000 เท่า — `Conversion_Purchase_Rate`
ที่ MaxxGPT ส่งมาเป็น "การซื้อต่อ 1,000 impression" แต่หน้าเว็บเอาไปแสดงเป็นเปอร์เซ็นต์ตรง ๆ · แก้ให้หาร 1,000 ก่อน ·
ผู้ใช้ที่ publish หน้านี้ไว้แล้วต้องสั่ง skill ให้ publish ทับอีกครั้งถึงจะได้ตัวที่แก้ · skill อื่นไม่เปลี่ยน

## 0.9.0 — ข้อความใน skill ตรงกับ MaxxGPT MCP รุ่น V4 (1.23.1)

ไล่ตรวจ skill กลุ่มวิเคราะห์ทั้ง 17 ตัวเทียบกับโค้ดของ MCP ทีละข้อ แล้วแก้จุดที่ skill บอก Claude ผิดหรือไม่ครบ · ชื่อ tool และ argument ไม่เปลี่ยน

- **สูตร Score** ของ Rising Stars (CTR สูง 40% + Impression น้อย 60%) และ Audience Growth (CPM ต่ำ 40% + Frequency ต่ำ 60%) — เดิมเขียนเป็นสูตรของ Top Rank
- **Top Rank** คืนไม่เกิน 5 แถวต่อระดับ · เมตริก purchase / roas ไม่มีคอลัมน์ต้นทุนต่อผล · **Bottom Rank** คัดเฉพาะโฆษณาที่ตั้งเป้าเป็นผลลัพธ์ชนิดที่เลือก ไม่ใช่ทั้งบัญชี
- **`job_id` ที่ส่งมา** ดูจาก `function_name` ของ `get_job` ก่อน (ตารางลายเซ็นเหลือเป็นทางสำรอง) · `data: null` = ผลหมดอายุ (เก็บ 7 วัน)
- **รหัส error** เป็นของ V4: งานที่ล้มอ่าน `data.error` (`META_TOKEN_INVALID` · `META_RATE_LIMITED` · `META_PERMISSION_DENIED` · `time_out`) · `SUBSCRIPTION_EXPIRED` · ข้อความ `Rate limit reached` · ตัดรหัสของระบบเดิมที่ไม่มีแล้ว และตัดประโยคที่บอกว่างานที่ time_out พลิกเป็นสำเร็จเองได้
- **`get_account_info`** มี `synced_at` · `account_status` / `timezone_name` เป็นค่าที่ MaxxGPT อ่านจาก Meta ล่าสุด · เปลี่ยนบัญชีต้องเรียกใหม่ด้วย `ad_account_id` เดียวกัน
- **Export** รับช่วงที่จบวันนี้ได้ (ตัวเลขวันนี้ยังไม่ครบ) · **Benchmark** สเต็ป 1 คืน `{ OV }` อย่างเดียว · **Spotlight** บอกรูปของ Good / Bad และเวลาที่ `spotlight_run` ใช้ได้ถึง 15 นาที
- แถวระดับโฆษณา / ad set ไม่มีชื่อแคมเปญติดมา ให้กำกับด้วย id (อยากได้ชื่อแคมเปญใช้ `maxxgpt-export-report`)
- หน้า **interest explorer** และ **audience heatmap**: คำตอบ error ของ MaxxGPT (ยังไม่ผูกบัญชี · เกินโควตา · แพ็กเกจหมดอายุ · เรียกถี่เกิน) ขึ้นเป็นข้อความบอกสาเหตุ ไม่ใช่ "ไม่พบผลลัพธ์" · heatmap ใช้สัญลักษณ์เงินตามสกุลของบัญชี และบอกว่าต้นทุนต่อการเข้าถึงคิดต่อ 1,000 คน · ผู้ใช้ที่ publish สองหน้านี้ไว้แล้วต้องสั่ง skill ให้ publish ทับ

## 0.9.1 — `get_dashboard_demographics` บอกบัญชีและเวลาของข้อมูล (MCP 1.23.2)

ตั้งแต่ MaxxGPT MCP 1.23.2 คำตอบของ `get_dashboard_demographics` มี `ad_account` (บัญชีของตาราง) และ `as_of` (เวลาที่ MaxxGPT ดึงจาก Meta ·
cache ต่อบัญชีไม่เกิน 60 นาที · `stale: true` = ดึงรอบใหม่ไม่สำเร็จ ใช้ชุดเก่า) ข้างตาราง 3 ช่วง เหมือน tool อื่น · skill 17 ตัวแก้ประโยคที่เคยบอกว่า
tool นี้ไม่แนบ `ad_account` · ตาราง ชื่อ tool และ argument ไม่เปลี่ยน · หน้าที่ publish ไว้แล้วไม่ต้อง publish ทับ

## 0.9.2 — เริ่มจากรายชื่อบัญชีใน MaxxGPT · ตั้งค่าบัญชีที่หน้าเว็บเท่านั้น

skill กลุ่มวิเคราะห์ 15 ตัว (ทุกตัวยกเว้น heatmap และ interest explorer) ขั้น 0 เรียก `list_ad_accounts` ก่อน: บัญชีเดียว = ใช้เลย ·
หลายบัญชีและผู้ใช้ไม่ได้บอก = ถามด้วย `AskUserQuestion` (เดิมใช้บัญชีที่เลือกไว้ในเว็บไปก่อน) · ไม่มีบัญชี / ผูกเกินโควตา = บอกให้ไปตั้งที่เว็บแล้วหยุด ·
แล้วส่ง `ad_account_id` ตัวเดียวกันให้ `get_account_info` และ tool วิเคราะห์ · ทั้ง 17 ตัวบอกชัดว่า MCP เชื่อมต่อ Meta / ผูก / ถอด / เปลี่ยนบัญชีและเพจที่เลือกไว้ไม่ได้
ต้องทำในเว็บ MaxxGPT เท่านั้น · ชื่อ tool และ argument ไม่เปลี่ยน · หน้าที่ publish ไว้แล้วไม่ต้อง publish ทับ

## 0.10.0 — ถอด interest explorer และ audience heatmap

`maxxgpt-interest-explorer` และ `maxxgpt-audience-heatmap` ออกจากชุดนี้ เพราะมีอยู่แล้วเป็นแท็บ Interest Finder และ Audience Heatmap
ของ MaxxGPT Workspace ในปลั๊กอิน `maxxgpt-artifact` (Heatmap ที่นั่นเลือกบัญชีที่ผูกไว้ได้) · เหลือ 20 skill ทั้งฝั่ง Claude และ ChatGPT
(ฝั่ง ChatGPT ไม่เคยมีสองตัวนี้) · หน้าที่ผู้ใช้ publish จากสองสกิลนี้ไว้แล้วยังใช้ต่อได้ แต่จะไม่ได้รับการแก้อีก · skill ที่เหลือไม่เปลี่ยน

## 0.11.0 — skill กลุ่มวางแผนเปลี่ยนชื่อเป็น `maxxgpt-*`

skill กลุ่มวางแผน 5 ตัวเปลี่ยนชื่อให้ขึ้นต้น `maxxgpt-` เหมือนกลุ่มวิเคราะห์ · เนื้อหาและวิธีทำงานไม่เปลี่ยน (ยังไม่เรียก MaxxGPT)

| ชื่อเดิม | ชื่อใหม่ |
|---------|---------|
| `maxideastudio-facebook-ads-business-analyst-v2` | `maxxgpt-business-analyzer` |
| `maxideastudio-video-breakdown` | `maxxgpt-video-breakdown` |
| `maxideastudio-image-breakdown` | `maxxgpt-image-breakdown` |
| `maxideastudio-content-angle-idea` | `maxxgpt-content-angle-ideas` |
| `maxideastudio-facebook-adslibrary-v3-8` | `maxxgpt-facebook-ads-library-analyzer` |

ผู้ใช้ที่ติดตั้งเป็นปลั๊กอิน กด Update แล้วเปิดแชทใหม่จะได้ชื่อใหม่แทนชื่อเดิม · ผู้ใช้ ChatGPT บนเว็บที่อัปโหลดสกิลแยกตัวที่หน้า Skills
ต้องลบ 5 ตัวชื่อเดิมออกเองก่อนอัปโหลดชุดใหม่ ไม่งั้นจะมีสกิลซ้ำสองชื่อ · skill กลุ่มวิเคราะห์ 15 ตัวไม่เปลี่ยน

## 0.11.1 — ช่วงวันที่เกิน 31 วันแบ่งยิงทีละช่วง

หลังบ้าน MaxxGPT ปฏิเสธช่วงที่ยาวเกิน 31 วัน (นับรวมวันแรกและวันสุดท้าย · `DATE_RANGE_TOO_LONG` · QA #136) และแพ็กเกจ FREE TRIAL
ดึงได้เฉพาะ 31 วันล่าสุด (`DATE_BEFORE_PLAN_LOOKBACK` · วันเริ่มเก่าสุดอยู่ที่ `plan.earliest_date_start` ของ get_account_info · QA #137)
→ skill วิเคราะห์ / จัดอันดับ / เทียบเมตริก / ส่งออก 14 ตัว (ไฟล์ `references/output-format.md`) เปลี่ยนจาก "เกิน 31 วัน = เตือนก่อนยิง"
เป็น "แบ่งเป็นช่วงละไม่เกิน 31 วันแล้วยิงทีละช่วง" · skill อื่นไม่เปลี่ยน

## 0.11.2 — บัญชี "รอเริ่มทดลอง" ไม่ใช่แพ็กเกจหมดอายุ (QA #322)

MaxxGPT V4 เริ่มนับ FREE TRIAL ตอนลูกค้าผูกบัญชีโฆษณาครั้งแรกที่เว็บ (ไม่ใช่ตอนสมัคร) · บัญชีที่สมัครแล้วยังไม่ผูก เรียก tool ได้รหัส `TRIAL_NOT_STARTED`
พร้อม `message` (ไทย) / `message_en` / `url` ของเว็บ MaxxGPT → skill ที่ใช้ MaxxGPT 15 ตัว (+ `maxxgpt-install` ของชุดเว็บ ChatGPT) บอกข้อความนั้นตามจริง
ให้ไปเชื่อม Meta และผูกบัญชีโฆษณาที่เว็บก่อน · **ห้ามบอกว่าแพ็กเกจหมดอายุ** และไม่ยิง tool อื่นต่อ · บัญชีที่หมดอายุจริงยังเป็น `SUBSCRIPTION_EXPIRED` เหมือนเดิม
ใช้ได้กับ MaxxGPT MCP ทุกรุ่น (รุ่นที่ยังไม่ส่งรหัสนี้ = ไม่มีอะไรเปลี่ยน)

## 0.13.0 — เพิ่ม 4 skill ที่ลองบน staging แล้ว (1 ธ.ค. 2569)

`maxxgpt-ads-autopilot` · `maxxgpt-creative-fatigue` · `maxxgpt-post-booster-idea` · `maxxgpt-interest-finder` (ตารางกลุ่มลงมือด้านบน) ย้ายจาก
`skills/maxxgpt-ads-staging/` (PR #856 ที่ปิดไว้) เข้าชุดจริง · รวม 24 skill ทั้ง Claude และ ChatGPT

- ต้องใช้ MaxxGPT MCP ที่เปิด `autopilot_*` และ `post_spotlight_*` แล้ว (prod 1.46.2 เปิดตั้งแต่ 30 พ.ย. 2569 16:30) · `get_page_business` ยังปิดบน prod — สองตัวที่ใช้ถือเป็น "ถ้ามี" ทำงานต่อได้โดยไม่มีข้อมูลธุรกิจของเพจ
- `maxxgpt-ads-autopilot`: ถามในการ์ดก่อนเปิด Autopilot ของบัญชี (`enabled: true` เฉพาะเมื่อผู้ใช้เลือกเปิด) · เกณฑ์อิงต้นทุนเป้าหมายของบัญชี ไม่ใช่จำนวนบาทตายตัว
- `maxxgpt-interest-finder` ทำงานเหมือนแท็บ Interest Finder ของ Workspace แต่อยู่ในแชท (0.10.0 เคยถอด `maxxgpt-interest-explorer` ด้วยเหตุผลนี้ · รอบนี้ตัดสินให้มีทั้งสองทาง)
- ข้ามเลข 0.12.0 เพราะชุด staging ใช้ไปแล้ว (`wip/156-plugin`)
- skill เดิม 20 ตัวไม่เปลี่ยน

## 0.14.0 — สกิลวางแผน 5 ตัวตรวจแพ็กเกจกับ MaxxGPT ก่อนเริ่ม (#990 ข้อ G6 · 14 ธ.ค. 2569)

`maxxgpt-business-analyzer` · `maxxgpt-content-angle-ideas` · `maxxgpt-facebook-ads-library-analyzer` · `maxxgpt-image-breakdown` · `maxxgpt-video-breakdown`
(AI ของลูกค้าทำงานเอง ไม่เรียก tool ของ MaxxGPT) เพิ่ม **ขั้นที่ 0**: เรียก `get_account_info` ก่อนเริ่มงาน
- `skills.<key>` เป็น `false` (Admin ปิดสกิลนี้ของแพ็กเกจ / บัญชี · แท็บ MCP กลุ่ม "สกิลที่ทำงานด้วย AI ของลูกค้า") = หยุด บอกข้อความจาก MaxxGPT `menu_messages.skills.<key>.message` / `message_en`
- 403 ทุกแบบ (รวม "ใช้งานผ่าน MCP" ปิด) = หยุด บอกตาม `message` / `message_en` + `url` · ยังไม่ต่อ connector MaxxGPT = บอกให้ต่อก่อน (**เดิม 5 ตัวนี้ใช้ได้โดยไม่ต้องต่อ MaxxGPT — ตั้งแต่รุ่นนี้ต้องต่อ**)
- ไม่มีช่อง `skills` (MaxxGPT MCP ก่อน 1.49.0) / `NO_AD_ACCOUNT` = ทำงานต่อตามปกติ
- ข้อจำกัด (Tester รับทราบ 14/12): ด่านอยู่ในไฟล์สกิล ลูกค้าที่แก้ไฟล์หรือสั่ง AI ให้ข้ามได้ · สกิลรุ่นก่อนหน้าที่ติดตั้งไว้ใช้ได้เหมือนเดิมจนกว่าจะอัปเดตปลั๊กอิน
- skill อื่น 19 ตัวไม่เปลี่ยน (ถูกกั้นที่ tool ของ MaxxGPT อยู่แล้ว)

## 0.15.0 — Creative Fatigue ใช้ลิงก์โพสต์จาก `fatigue_report` เลิกเรียก `analysis_export_ads` (#1018 · 17 ธ.ค. 2569)

`maxxgpt-creative-fatigue`: ตัดขั้น "ลิงก์โพสต์" (`analysis_export_ads` → `get_job`) ออก · ลิงก์ใช้ `ads[].post_url` ที่ `fatigue_report` ส่งมาเอง (โหมด `job_id` ได้ `post_urls`) ·
`null` / ไม่มีช่อง (รายงานที่รันก่อน MaxxGPT เพิ่มช่องนี้) = "ไม่พบลิงก์" · เอา `analysis_export_ads` ออกจากตาราง tool ของสกิล
- เหตุผล: แพ็กเกจที่ปิดแถว Export Ads Report ในแท็บ MCP ต้องดึง export ผ่านแอป AI ไม่ได้จริง — MaxxGPT เอา Creative Fatigue ออกจากรายการใช้ร่วมของ `analysis_export_ads` แล้ว (เหลือ Ad Autopilot)
- ต้องใช้ MaxxGPT MCP ที่มี `ads[].post_url` (หลัง 1.49.0) · MCP รุ่นก่อนหน้า = สกิลรุ่นนี้ได้รายงานครบแต่ทุกตัวเป็น "ไม่พบลิงก์"
- สกิลรุ่น 0.14.0 ที่ยังไม่อัปเดต + แพ็กเกจปิด Export แต่เปิด Creative Fatigue = ขั้นลิงก์ได้ 403 ของ Export · รายงานยังได้แต่ไม่มีลิงก์ (รับได้ช่วงสั้น ๆ จนลูกค้าอัปเดต)
- skill อื่น 23 ตัวไม่เปลี่ยน

## 0.16.0 — สกิลที่ใช้ tool ของ MaxxGPT เช็กเมนูของแพ็กเกจตั้งแต่ข้อความแรก ก่อนถามผู้ใช้ (#1035 · 18 ธ.ค. 2569)

เดิมสกิลถามบัญชี / ช่วงวัน (หรือเรียก tool อื่น) ก่อน แล้วค่อยเจอ 403 ของเมนูที่แพ็กเกจปิด — ลูกค้าต้องตอบคำถามเปล่า 1 รอบ
19 สกิลเพิ่ม **ขั้น 0.0**: เรียก `get_account_info` แบบไม่ส่ง argument เป็น tool แรก แล้วอ่าน `mcp_menus.<key>` + ข้อความ `menu_messages.mcp_menus.<key>` (`message` / `message_en` / `url` ตัวเดียวกับ 403 ทุกตัวอักษร · MaxxGPT MCP 1.49.1)
- เมนูหลักปิด = หยุดตั้งแต่ข้อความแรก บอกด้วยข้อความของ MaxxGPT + ลิงก์ · ไม่ถาม ไม่เรียก tool อื่น · `get_account_info` เองตอบ 403 = หยุดตามข้อความนั้น
- รายเมนู: Ad Metric Benchmark · Ad Spotlight · Creative Fatigue · Interest Finder · Export Report (ดูแค่ `export_ads_report` แม้ Ad Autopilot เปิด) · Analysis 6 หมวด · Rank 4 ตัว
- Post Booster Idea: `boost_post` ปิด = หยุด · Ad Metric Benchmark ปิด = ทำขั้น 1–4 บอกตั้งแต่ต้นว่าขั้น 5 ไม่มีต้นทุนจริงของบัญชี ไม่เรียก `ad_benchmark_overview` (ใช้ต้นทุนเป้าหมายของธุรกิจ / ถามผู้ใช้แทน)
- Interest Finder / Post Booster Idea เดิมไม่เรียก `get_account_info` เลย → เพิ่ม · Ad Metric Benchmark เดิมถามบัญชีก่อนแล้วค่อยเรียก → ย้ายขึ้นก่อน
- เมนูรวม Performance Analysis / Analyze by MaxideaStudio: ปุ่มเลือกหัวข้อแสดงเฉพาะหัวข้อที่เปิด + 1 บรรทัดบอกหัวข้อที่ใช้ไม่ได้ · ปิดหมด = บอกแล้วหยุด · ส่ง `job_id` ของหัวข้อที่ปิด = บอกข้อความของหัวข้อนั้น ไม่แสดงผล
- Ads Autopilot: Autopilot เปิด = เต็มเหมือนเดิม · Autopilot ปิดแต่ Export เปิด = วิเคราะห์ + ใบตั้งค่าแบบซ้อมให้กรอกเอง (แบบ `PLAN_NOT_INCLUDED`) บอกตั้งแต่ต้นว่าบันทึกเข้าระบบไม่ได้ ไม่เรียก `autopilot_*` · ปิดทั้งคู่ = บอกแล้วหยุด
- บัญชีโฆษณา: ผลของขั้น 0.0 คือบัญชีที่เลือกไว้ในเว็บ — งานใช้บัญชีนี้ = ไม่เรียกซ้ำ (จำนวนครั้งเท่าเดิม) · เปลี่ยนบัญชียังเรียก `get_account_info` พร้อม `ad_account_id` ตามกติกาเดิม
- กล่องรหัส: แก้คำอธิบาย `NOT_ENTITLED` ที่ไม่ตรง + เพิ่ม "403 ที่ไม่มี `code`" (เมนูที่แพ็กเกจปิด → บอกตาม `message` / `url` ห้ามลองซ้ำ · เกิดได้แม้ `get_account_info` บอกว่าเปิด เมื่อทีมงานแก้แพ็กเกจระหว่างคุย) · Post Booster / Interest Finder เปลี่ยน `FREE_TRIAL_MCP_DISABLED` (รหัสเดิม) เป็นแบบเดียวกัน
- เมนูที่ซ่อนบนเว็บ (`hidden: true` ใน entry): บอกได้เฉพาะเมนูหลักของสกิลที่ลูกค้าสั่งเอง · เมนูอื่นที่ซ่อนห้ามเอ่ยชื่อ (เมนูรวมไม่ใส่เป็นปุ่ม / ไม่อยู่ในบรรทัดหัวข้อที่ใช้ไม่ได้ · ทุกหัวข้อปิดและซ่อน = ข้อความกลาง `menu_messages.mcp_hidden` ไม่มีชื่อหัวข้อ · Post Booster ข้ามต้นทุนจริงเงียบ ๆ ถ้า Benchmark ซ่อน)
- MaxxGPT MCP ที่ยังไม่มี `menu_messages.mcp_menus` (หรือไม่มี `mcp_menus`) = ทำงานแบบเดิม (403 ตอนเรียก tool ยังเป็นด่านสุดท้าย) · สกิลห้ามแต่งข้อความเอง
- skill วางแผน 5 ตัวไม่เปลี่ยน

## Version

0.16.0
