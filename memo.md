# Teardown sản phẩm AI: Cursor (Anysphere): lớp bọc mỏng hay dày?

- **Sản phẩm:** Cursor, trình soạn code AI (fork từ VS Code) của Anysphere, nay là công ty con của SpaceX
- **Họ tên:** Đoàn Công Hải
- **Mã học viên:** 2A202603739
- **Ngày làm:** 30/11/2026

**Vì sao chọn Cursor:** Cursor là ví dụ “wrapper” nổi tiếng nhất của mảng lập trình. Lúc đầu nó gần như chỉ là VS Code cộng thêm GPT‑4/Claude. Rồi ba hãng model lần lượt bước thẳng vào mảng này: Anthropic có Claude Code, OpenAI có Codex, còn xAI thì mua luôn Cursor. Hiếm có sản phẩm nào cho thấy rõ như vậy câu “model làm được thì model sẽ làm”. Chỉ trong 3 năm, Cursor đã đổi hướng nhiều lần để tự dày lớp bọc: tự làm model Tab, tự train Composer, mua công cụ review code. Vì thế đây là ca rất hợp để kiểm xem lớp nào bền, lớp nào không.

> Quy ước: mọi khẳng định đều có link. Chỗ nào không có link hoặc chỉ dựa trên nguồn thứ cấp thì ghi rõ **(giả định)** hoặc **(nguồn thứ cấp)**.

---

## §1 Timeline: các nước đi lớn

| Thời điểm | Nước đi | Bối cảnh lúc đó | Vì sao là nước đi lớn | Link |
|---|---|---|---|---|
| 10/2023 | Anysphere gọi vốn seed 8 triệu USD, do OpenAI Startup Fund dẫn, để làm “IDE gốc AI” là Cursor (fork VS Code) | GitHub Copilot đang thống trị ở dạng extension gợi ý từng dòng; GPT‑4 vừa ra | Chọn **làm cả editor** thay vì làm extension, nên được kiểm soát toàn bộ giao diện và ngữ cảnh. Đây là nền cho mọi nước đi sau | [TechCrunch](https://techcrunch.com/2023/10/11/anysphere-raises-8m-from-openai-to-build-an-ai-powered-ide/) |
| 11/2024 | Mua **Supermaven** (công ty làm model autocomplete) để làm model Tab riêng | Có quỹ trả giá tới ~2,5 tỷ USD dù Cursor không gọi vốn; Copilot bắt đầu cho chọn nhiều model | Lần đầu Cursor **sở hữu một model**, dù nhỏ, cho tính năng dùng nhiều nhất (Tab), thay vì chỉ đi thuê | [Cursor blog](https://cursor.com/blog/supermaven) · [TechCrunch](https://techcrunch.com/2024/11/12/anysphere-acquires-supermaven-to-beef-up-cursor/) |
| 16/6/2025 → 4/7/2025 | **Đổi giá**: gói Pro chuyển từ “500 request” sang “hạn mức theo chi phí compute”, thêm gói Ultra 200 USD. Sau làn sóng phản đối thì xin lỗi và hoàn tiền | Claude Code (2/2025) và OpenAI Codex (5/2025) vừa ra, bán theo gói thuê bao của chính hãng model; model agent tốn token hơn nhiều | Lộ ra rằng **biên lợi nhuận của Cursor nằm trong tay hãng model**: giá API tăng thì Cursor phải đẩy chi phí sang người dùng. Lòng tin bị tổn hại | [Cursor: Clarifying our pricing](https://cursor.com/blog/june-2025-pricing) · [TechCrunch](https://techcrunch.com/2025/07/07/cursor-apologizes-for-unclear-pricing-changes-that-upset-users/) |
| 29/10/2025 | **Cursor 2.0 + Composer**, model coding đầu tiên tự train (RL), “nhanh gấp 4 lần model cùng độ thông minh”. Giao diện chuyển sang lấy agent làm trung tâm, chạy song song tới 8 agent | Claude Code và Codex đã thành đối thủ trực tiếp; Anthropic từng cắt quyền truy cập Claude của Windsurf (6/2025) | Chuyển từ “wrapper đa model” sang **vừa là hãng model vừa là app**. Đây là cách giảm phụ thuộc vào nhà cung cấp chính đang cạnh tranh với mình | [Cursor 2.0](https://cursor.com/blog/2-0) · [Composer](https://cursor.com/blog/composer) |
| 19/12/2025 | Mua **Graphite** (review code bằng AI, “stacked PR”), sau khi đã ra **Bugbot** | Code do AI viết nhiều hơn nên khâu review thành nút thắt; CodeRabbit được định giá 550 triệu USD | Mở rộng từ “viết code” sang **quy trình của cả đội** (viết → review → merge), tức là bước ra ngoài phần model làm được | [TechCrunch](https://techcrunch.com/2025/12/19/cursor-continues-acquisition-spree-with-graphite-deal/) · [Bugbot](https://cursor.com/blog/bugbot-out-of-beta) |
| 3/2026 | **Composer 2** ra mắt. Sau đó Cursor thừa nhận nó được xây trên model mở **Kimi K2.5** (Moonshot), khoảng 1/4 compute đến từ base, 3/4 là train thêm của Cursor | Model mở Trung Quốc mạnh lên nhanh, rẻ | Cho thấy “model riêng” của Cursor thực chất là **lớp RL và dữ liệu riêng phủ trên model mở**. Việc không công bố từ đầu làm tổn hại lòng tin | [TechCrunch](https://techcrunch.com/2026/03/22/cursor-admits-its-new-coding-model-was-built-on-top-of-moonshot-ais-kimi/) |
| 21/4/2026 → 14/8/2026 | **SpaceX (đã sáp nhập xAI) giành quyền mua Cursor với giá 60 tỷ USD**, thực hiện quyền mua ngày 16/6 và hoàn tất ngày 14/8/2026 | xAI cần sản phẩm coding để đấu Codex và Claude Code; Cursor đạt ~3 tỷ USD doanh thu năm hoá (5/2026) | Cursor **thôi là bên trung lập** giữa các hãng model và trở thành “app của một hãng model” | [CNBC 21/4/2026](https://www.cnbc.com/2026/04/21/spacex-says-it-can-buy-cursor-later-this-year-for-60-billion-or-pay-10-billion-for-our-work-together.html) · [Wikipedia (có trích 8‑K)](https://en.wikipedia.org/wiki/Cursor_(company)) |
| 28/8/2026 | **OpenAI báo sẽ cắt hợp đồng cung cấp model cho Cursor** (đề xuất ngày 12/11/2026). Anthropic tuyên bố tiếp tục và tăng compute cho Claude trong Cursor | Hệ quả trực tiếp của thương vụ SpaceX; điều khoản “change of control” | Phép thử thật của câu hỏi “phụ thuộc model”. CEO nói OpenAI chỉ chiếm ~5% lưu lượng | [CNBC 29/8/2026](https://www.cnbc.com/2026/08/29/openai-cursor-spacex-model-access.html) · [CIO](https://www.cio.com/article/4216508/cursor-customers-will-lose-access-to-openai-coding-models-in-november-2.html) |
| 12/10/2026 | **Đổi cách thu tiền**: Cursor nằm trong gói “The X Subscription” (cùng Grok và X Premium). Gói Plus 8 USD chỉ có model Grok; model bên thứ ba (Claude, GPT) chỉ có từ gói Premium 30 USD trở lên và tính thêm theo giá API | Sau khi về SpaceX; xAI cần người dùng cho Grok | Cursor bắt đầu dùng chỗ đứng trong editor để **đẩy model của chủ mới**. Model của hãng khác thành “phụ phí” | [cursor.com/pricing](https://cursor.com/pricing) · [madrobot.blog](https://madrobot.blog/2026/10/13/x-subscription-grok-cursor-x-premium-one-plan-price/) (nguồn thứ cấp) |

Bối cảnh đối thủ được nhắc ở trên: [Claude Code ra cùng Claude 3.7 Sonnet, 2/2025](https://www.anthropic.com/news/claude-3-7-sonnet) · [OpenAI Codex, 5/2025](https://openai.com/index/introducing-codex/) · [Anthropic hạn chế Claude cho Windsurf, 6/2025](https://techcrunch.com/2025/06/03/windsurf-says-anthropic-is-limiting-its-direct-access-to-claude-ai-models).

**Nhìn cả dòng thời gian:** các nước đi của Cursor đi theo một hướng rõ. Ban đầu là wrapper đa model (2023). Sau đó sở hữu dần các model của mình: Tab năm 2024, Composer năm 2025. Tiếp theo là ôm thêm quy trình của cả đội: Bugbot, Graphite. Cuối cùng là bán mình cho một hãng model (2026).

---

## §2 JTBD và bốn lực

**Nhóm người dùng cụ thể:** lập trình viên chuyên nghiệp trong các đội phần mềm (startup tới doanh nghiệp) làm việc mỗi ngày trên **codebase đã có sẵn và khá lớn**, không phải người mới học hay người “vibe code” làm app demo. Doanh thu của Cursor ngày càng đến từ khách doanh nghiệp ([TechCrunch 6/2025](https://techcrunch.com/2025/06/05/cursors-anysphere-nabs-9-9b-valuation-soars-past-500m-arr/)).

### JTBD chính

> **Khi** tôi phải thêm tính năng hoặc sửa lỗi trong một codebase lớn mà tôi không thuộc hết, **tôi muốn** giao phần việc lặp lại và việc dò tìm cho AI ngay trong chỗ tôi đang viết code, mà vẫn xem và duyệt được từng thay đổi, **để** ship nhanh hơn mà không làm vỡ code của cả đội.

**Trước đây làm thế nào:**
- Gõ tay trong VS Code hoặc JetBrains, tra Stack Overflow và tài liệu.
- Từ 2022: dùng **GitHub Copilot** gợi ý từng dòng (không hiểu cả repo).
- Từ 2023: **copy‑paste code qua lại với ô chat ChatGPT** (mất ngữ cảnh, phải tự dán kết quả vào đúng file).

### Bốn lực

| Lực | Cụ thể với Cursor | Bằng chứng |
|---|---|---|
| **Đẩy** (cách cũ phiền ở đâu) | Copy‑paste với ChatGPT mất ngữ cảnh repo, phải tự dán kết quả vào từng file. Copilot đời đầu chỉ gợi ý từng dòng, không sửa nhiều file cùng lúc. Việc lặp lại (boilerplate, đổi tên hàng loạt, viết test) chiếm nhiều thời gian | Lý do Cursor chọn làm cả editor: [TechCrunch 2023](https://techcrunch.com/2023/10/11/anysphere-raises-8m-from-openai-to-build-an-ai-powered-ide/). Supermaven cũng bỏ hướng extension vì “extension APIs were blocking” ([Cursor blog](https://cursor.com/blog/supermaven)) |
| **Kéo** (hút ở điểm nào) | (1) **Tab** đoán cả lần sửa tiếp theo, chấp nhận bằng một phím. (2) **Agent sửa nhiều file và cho xem diff** trước khi nhận. (3) Index cả codebase nên hỏi được về repo. (4) **Chọn được model tốt nhất lúc đó** (Claude, GPT, Gemini…) trong một chỗ. (5) Fork VS Code nên giữ nguyên extension và phím tắt, đổi sang gần như không tốn công | [Tab RL](https://cursor.com/blog/tab-rl) · [Cursor 2.0](https://cursor.com/blog/2-0) · [Danh sách model](https://cursor.com/docs/models) |
| **Thói quen** (giữ ở cách cũ) | Người dùng **JetBrains** (IntelliJ, PyCharm) không muốn rời IDE của mình. Công ty đã mua sẵn **Copilot** qua hợp đồng GitHub hoặc Microsoft. Dev quen terminal thì thấy agent chạy trong terminal (Claude Code) hợp hơn một editor mới | Thói quen dùng terminal là định vị chính của Claude Code ([Anthropic](https://www.anthropic.com/news/claude-3-7-sonnet)). Phần JetBrains và Copilot là **giả định** từ quan sát phổ biến |
| **Nỗi lo** (lo gì khi đổi) | (1) **Lộ code nguồn** cho bên thứ ba, nên Cursor phải có Privacy Mode và SOC 2. (2) **Hoá đơn khó đoán**: vụ đổi giá 6/2025 và các review 1–2 sao về bị tính phí bất ngờ. (3) **AI viết sai hoặc phá code**. (4) Từ 2026: lo **Cursor bị chủ mới lái** (mất model OpenAI, bị đẩy dùng Grok, gói gắn với X) | [Security](https://cursor.com/security) · [Pricing apology](https://cursor.com/blog/june-2025-pricing) · [Trustpilot](https://www.trustpilot.com/review/cursor.com) · [CNBC 8/2026](https://www.cnbc.com/2026/08/29/openai-cursor-spacex-model-access.html) · vụ bot hỗ trợ “Sam” bịa chính sách: [Ars Technica 4/2025](https://arstechnica.com/ai/2025/04/cursor-ai-support-bot-invents-fake-policy-and-triggers-user-uproar/) |

### Lực mạnh nhất

**Lực kéo mạnh nhất**, và lực này giờ đang chạy theo cả hai chiều. Giai đoạn 2023–2025, Cursor thắng vì sức kéo: Tab, agent sửa nhiều file, model tốt nhất. Thói quen gần như không cản được, vì Cursor là fork VS Code nên chuyển sang chỉ mất vài phút. Doanh thu từ 100 triệu USD (1/2025) lên trên 500 triệu USD (6/2025) cho thấy điều đó ([TechCrunch](https://techcrunch.com/2025/06/05/cursors-anysphere-nabs-9-9b-valuation-soars-past-500m-arr/)). Nhưng chính vì thói quen yếu nên **người dùng cũng rời Cursor dễ như lúc đến**. Khi Claude Code và Codex có sức kéo tương đương (model mạnh nhất, giá gói của chính hãng model), lực kéo trở thành đối thủ thật của Cursor, giống ca ChatGPT với Chegg. Theo các bài tổng hợp khảo sát của JetBrains, tỷ lệ lập trình viên dùng **Claude Code** ở nơi làm việc tăng từ ~18% (1/2026) lên ~39% (5–7/2026), còn **Cursor** giảm từ ~18% xuống ~12% ([ADTmag](https://adtmag.com/articles/jetbrains-survey-finds-ai-coding-agents-becoming-routine-developer-tools.aspx), **nguồn thứ cấp**: chưa mở được báo cáo gốc của JetBrains; một người có thể dùng nhiều công cụ cùng lúc, và khảo sát không đo trực tiếp việc chuyển từ công cụ này sang công cụ khác). Vì vậy tôi chỉ xem đây là tín hiệu, không phải số liệu chắc chắn. Doanh thu Cursor vẫn tăng trong cùng thời gian, tới ~3 tỷ USD/năm vào 5/2026 ([Bloomberg](https://www.bloomberg.com/news/articles/2026-05-21/cursor-hits-3-billion-annual-sales-rate-ahead-of-spacex-deal)). Điều này cho thấy khách doanh nghiệp (mua theo đội) giữ chân tốt hơn dev cá nhân.

---

## §3 Wrapper hay moat: lớp bọc dày tới đâu?

### Bậc 1: Bóc lớp (có hay không, kèm bằng chứng)

| # | Lớp | Có? | Bằng chứng |
|---|---|---|---|
| 1 | **Model nền** | Có, kiểu lai | Chủ yếu đi thuê (Claude, GPT, Gemini…, xem [docs/models](https://cursor.com/docs/models)). Tự có model **Tab** (từ [Supermaven](https://cursor.com/blog/supermaven)) và **Composer**, train RL trên base mở Kimi ([TechCrunch](https://techcrunch.com/2026/03/22/cursor-admits-its-new-coding-model-was-built-on-top-of-moonshot-ais-kimi/)). Sau thương vụ SpaceX, Grok được xếp vào nhóm “Cursor models” |
| 2 | **Giao diện và prompt** | Có | Fork VS Code, giao diện agent, xem diff, chạy song song nhiều agent bằng git worktree ([Cursor 2.0](https://cursor.com/blog/2-0)). Prompt hệ thống và cách gọi công cụ (tìm kiếm ngữ nghĩa trong repo) ([Composer](https://cursor.com/blog/composer)) |
| 3 | **Quy trình** | Có, đang dày lên | **Bugbot** review PR trên GitHub ([blog](https://cursor.com/blog/bugbot-out-of-beta)), **Graphite** stacked PR ([TechCrunch](https://techcrunch.com/2025/12/19/cursor-continues-acquisition-spree-with-graphite-deal/)), agent chạy trên cloud, web và mobile ([agent-web](https://cursor.com/blog/agent-web)), CLI ([blog](https://cursor.com/blog/cli)). Có quản trị cho đội: admin bật Privacy Mode cho cả team ([Security](https://cursor.com/security)) |
| 4 | **Tích hợp vào việc hằng ngày** | Có, rất mạnh | Cursor **chính là editor**, nơi dev ngồi 6–8 tiếng mỗi ngày. Nối với git và GitHub qua Bugbot và Graphite. Giữ được hệ extension của VS Code |
| 5 | **Dữ liệu riêng của khách** | Có một phần | Có index codebase của khách, nhưng **repo vẫn thuộc khách**, và tool nào được cấp quyền cũng đọc được (Claude Code, Codex đọc thẳng repo). Thứ thật sự chỉ Cursor có là **dữ liệu hành vi**: Tab xử lý hơn 400 triệu request mỗi ngày, mỗi lần chấp nhận hay từ chối là một tín hiệu để train online RL ([Tab RL](https://cursor.com/blog/tab-rl)) |
| 6 | **Cách đánh giá chất lượng** | Có | “Tốt” được đo bằng **hành vi thật của dev**: tỷ lệ chấp nhận gợi ý, Tab mới đưa ít hơn 21% gợi ý nhưng tỷ lệ chấp nhận cao hơn 28% ([Tab RL](https://cursor.com/blog/tab-rl)), cộng benchmark nội bộ CursorBench ([SiliconANGLE](https://siliconangle.com/2026/03/19/vibe-coding-startup-cursor-launches-programming-optimized-composer-2-model/)). Không có “chuyên gia ngành” chấm như Harvey; người chấm chính là dev dùng hằng ngày |
| 7 | **Kênh và lòng tin** | Có nhưng đang mòn | Kênh: lan truyền từ dưới lên giữa các dev, rồi bán cho doanh nghiệp (SOC 2 Type II, [Security](https://cursor.com/security)). Lòng tin bị tổn hại bốn lần: đổi giá 6/2025, bot “Sam” bịa chính sách 4/2025, giấu base Kimi 3/2026, và mất vị thế trung lập sau khi về SpaceX 2026 |
| 8 | **Phụ thuộc model** | Cao, đang giảm | Về kỹ thuật thì đổi model rất dễ (một menu chọn model). Về kinh doanh thì rất phụ thuộc: tiền lời nằm ở giá API ([vụ đổi giá](https://cursor.com/blog/june-2025-pricing)), và hãng model có thể cắt nguồn ([Windsurf 2025](https://techcrunch.com/2025/06/03/windsurf-says-anthropic-is-limiting-its-direct-access-to-claude-ai-models), [OpenAI với Cursor 2026](https://www.cnbc.com/2026/08/29/openai-cursor-spacex-model-access.html)). Composer và Grok giảm bớt phụ thuộc này |

**Nối với Bước 2:**
- Lớp giúp làm JTBD tốt hơn: **giao diện xem diff và duyệt thay đổi** (lớp 2) cùng **index repo** (lớp 5) giúp “giao việc nhưng vẫn duyệt được”. **Bugbot và Graphite** (lớp 3) giúp “không làm vỡ code của đội”.
- Lớp tạo lực giữ mạnh nhất: **lớp 3 và 4 khi dùng theo đội**. Khi cả team đã cấu hình rule, Privacy Mode, quy trình review PR và stacked PR trên Cursor, việc rời đi không còn là chuyện một người đổi editor mà là chuyện cả đội đổi quy trình. Với dev dùng một mình, lực giữ gần như bằng 0, như đã nói ở §2.

### Bậc 2: Thử “model ngày mai”

> *Nếu model nền ngày mai tự làm được tính năng chính (sửa code nhiều file theo yêu cầu), lớp này còn giúp khách tốt hơn ở điểm nào?*

| Lớp | Nhãn | Vì sao |
|---|---|---|
| 1a. Gọi model frontier của hãng khác | **Bù model yếu (loại một)** | Model càng mạnh thì hãng model càng tự bán thẳng (Claude Code, Codex), lại rẻ hơn vì không qua trung gian. Cursor chỉ là người bán lại |
| 1b. Model tự train (Tab, Composer) | **Bền một phần (loại hai)** | Giá trị không nằm ở “thông minh hơn” (Composer vẫn thua GPT‑5 và Sonnet 4.5 ở vài benchmark, [VentureBeat](https://venturebeat.com/ai/vibe-coding-platform-cursor-releases-first-in-house-llm-composer-promising)) mà ở **nhanh, rẻ, tối ưu cho đúng editor của Cursor**. Lợi thế này còn khi model nền mạnh lên, nhưng sẽ hẹp lại nếu model nền cũng rẻ và nhanh |
| 2. Giao diện agent, prompt, xem diff | **Bù model yếu (loại một)** | Việc “chia nhỏ task, ghép ngữ cảnh, prompt khéo” là để bù cho model chưa tự lo được. Model mạnh hơn thì phần này co lại, và các hãng model đều đã có giao diện tương đương (Codex app, extension Claude Code cho VS Code) |
| 3. Quy trình (Bugbot, Graphite, agent cloud, quản trị đội) | **Bền (loại hai)** | Model có giỏi tới đâu thì code vẫn phải qua review, merge và phân quyền của đội. Model càng viết nhiều code thì **khâu review càng thành nút thắt**, nên lớp này còn có giá trị tăng lên |
| 4. Chỗ đứng trong editor hằng ngày | **Bền (loại hai)** | Model không tự có “chỗ ngồi” trên màn hình dev. Ai sở hữu nơi dev làm việc người đó giữ được dòng tương tác. Rủi ro: agent có thể không cần editor (chạy nền trên cloud) |
| 5. Dữ liệu hành vi (chấp nhận/từ chối, 400 triệu request mỗi ngày) | **Bền (loại hai)** | Model nền mạnh lên không tự có dữ liệu về việc dev trong Cursor *chấp nhận gì*. Đây là nhiên liệu để Cursor train model riêng. Riêng phần **index repo** thì là **loại một**, vì ai được cấp quyền đọc repo cũng làm được |
| 6. Cách đánh giá (online RL theo hành vi thật) | **Bền (loại hai)** | Định nghĩa “tốt” theo hành vi của chính người dùng Cursor là thứ ngoài model. Nhưng nó chỉ bền khi đi cùng lớp 5 |
| 7. Kênh và lòng tin | **Bền nhưng đang mòn** | Hợp đồng doanh nghiệp và SOC 2 là thứ ngoài model. Nhưng lòng tin kiểu “bên trung lập chọn model tốt nhất cho bạn” **đã mất** khi Cursor thuộc về một hãng model và bắt đầu ưu tiên Grok |
| 8. Phụ thuộc model | **(Rủi ro, không phải giá trị)** | Đây là điểm yếu: hai lần hãng model cắt nguồn (Windsurf 2025, OpenAI với Cursor 2026) cho thấy app đứng trên model của đối thủ thì không chủ động được |

Như vậy có 3 lớp loại một (1a, 2, phần index repo) và 4–5 lớp loại hai (1b, 3, 4, 5, 6). Lớp 7 đang chuyển từ bền sang yếu.

**Phản biện đã cân nhắc cho hai nhãn dễ bị tranh cãi nhất:**

- **Lớp 4 (editor), có nên đổi thành “bù model yếu”?** *Lý lẽ phản bác:* khi model đủ mạnh để tự làm cả task trên cloud (Codex cloud, agent nền của chính Cursor), dev không cần ngồi trong editor để “cầm tay” AI nữa, nên editor mất vai trò. *Vì sao vẫn giữ nhãn “bền”:* code vẫn phải được người đọc, duyệt và sửa ở đâu đó, và editor là nơi làm việc đó. Ngay cả hãng model cũng phải chen vào editor (extension Claude Code, Codex cho VS Code và JetBrains) chứ không bỏ qua nó. Tuy vậy, đây là nhãn **yếu nhất** trong các lớp bền. Nếu ở §4 thấy agent nền chiếm phần lớn lưu lượng, lớp này sẽ hạ xuống loại một.
- **Lớp 1b (model tự train), có nên là “bền” hẳn?** *Lý lẽ ủng hộ:* Composer 2 tự train ~3/4 compute trên dữ liệu riêng ([TechCrunch](https://techcrunch.com/2026/03/22/cursor-admits-its-new-coding-model-was-built-on-top-of-moonshot-ais-kimi/)). *Vì sao chỉ ghi “bền một phần”:* base là model mở mà ai cũng lấy được, và lợi thế chính là tốc độ hay giá chứ chưa phải độ thông minh. Model nền rẻ đi thì lợi thế này co lại, nên nó nằm giữa loại một và loại hai.

### Bậc 3: Thử “chép trong 6 tháng” (chỉ với các lớp bền)

| Lớp bền | Muốn chép cần gì | Hãng model đã bước vào chưa? | Ghép với lớp khác? |
|---|---|---|---|
| 1b. Model tự train | Lượng lớn compute cho RL, đội nghiên cứu, **dữ liệu hành vi** (lớp 5). Hãng model có sẵn hai thứ đầu và có cả model base tốt hơn | **Có.** OpenAI có các model chuyên code GPT‑5‑Codex; Anthropic tối ưu Claude cho Claude Code. Cả hai đều có model riêng tốt hơn Composer ở model mạnh nhất (xem [docs/models](https://cursor.com/docs/models)) | Có, ghép với 5 và 6: model được train trên đúng dữ liệu và đúng thước đo của editor |
| 3. Quy trình review và đội | Kỹ sư (vài tháng là làm được), **quan hệ với khách doanh nghiệp**, quyền truy cập GitHub của tổ chức | **Có.** OpenAI Codex làm task trên cloud và tạo PR ([OpenAI](https://openai.com/index/introducing-codex/)); Claude Code chạy được trong GitHub Actions: trả lời khi được @claude, review PR, biến issue thành PR ([Claude Code docs](https://code.claude.com/docs/en/github-actions)). Cursor phải **mua** Graphite mới có stacked PR, nghĩa là chính Cursor cũng thấy lớp này mua được | Có, ghép với 4: review ngay trong editor nơi code được viết |
| 4. Chỗ đứng trong editor | Fork VS Code thì ai cũng làm được (Windsurf đã làm). **Khó chép là thói quen của cả đội**, không phải code | **Gián tiếp.** Hãng model không làm editor mà chen vào editor có sẵn (extension Claude Code, Codex cho VS Code và JetBrains) | Có, ghép với 3 và 5 |
| 5. Dữ liệu hành vi | **Không chép được trong 6 tháng**, vì phải có lượng người dùng tương đương. Nhưng hãng model **đã có dữ liệu riêng tương đương** từ chính agent của họ (Claude Code, Codex) | **Có.** Mỗi lần dùng Claude Code hay Codex sinh ra dữ liệu hành vi cho Anthropic hay OpenAI | Có, đây là “nhiên liệu” cho 1b và 6 |
| 6. Cách đánh giá | Cần lớp 5 đi kèm, bản thân phương pháp thì không bí mật ([Cursor tự công bố](https://cursor.com/blog/tab-rl)) | Hãng model có quy trình eval riêng | Chỉ có nghĩa khi ghép với 5 |
| 7. Kênh doanh nghiệp | Đội sales, chứng nhận bảo mật, thời gian (1–2 năm) | **Có.** Anthropic bán Claude Code cho doanh nghiệp; GitHub Copilot có sẵn kênh của Microsoft | Có, nhưng lòng tin “trung lập” không còn để ghép |

**Nhận xét ghép lớp:** điểm mạnh nhất của Cursor là vòng **5 → 6 → 1b → 4**: dev dùng editor, sinh dữ liệu chấp nhận/từ chối, dữ liệu này cho thước đo, thước đo dùng để train Tab và Composer, model tốt hơn thì editor tốt hơn. Chép riêng từng lớp thì dễ (fork VS Code, mua một công cụ review), **chép cả vòng thì khó**. Nhưng vòng này có hai lỗ hổng. (a) Hãng model **có vòng tương đương** với lượng người dùng của chính họ, lại có model base mạnh hơn. (b) Model tự train chỉ thắng về tốc độ và giá, chưa thắng ở mức model mạnh nhất. Nên khách vẫn cần Claude hoặc GPT, tức là vẫn phụ thuộc lớp 1a.

### Bậc 4: Kết luận

**Độ dày: Vừa** (đã dày lên từ “mỏng” năm 2023–2024, nhưng chưa thành “dày”).

- Không mỏng: có 4–5 lớp bền thật (quy trình, chỗ đứng trong editor, dữ liệu hành vi, thước đo, model tự train), và chúng **đã bắt đầu ghép thành vòng** từ cuối 2025.
- Không dày: (1) lớp nào cũng có hãng model làm tương đương trong vài tháng; (2) không có thứ như “chuyên môn ngành” hay “dữ liệu chỉ khách này có” kiểu Harvey, vì repo vẫn là của khách; (3) lòng tin trung lập, thứ từng là lý do để chọn Cursor, đã mất khi về SpaceX.

> **Lớp bọc của Cursor ở mức vừa, vì phần “gọi model frontier qua giao diện agent” đã bị Claude Code và Codex làm được, còn phần bền (dữ liệu hành vi từ hàng trăm triệu lượt Tab mỗi ngày, model tự train trên dữ liệu đó, quy trình review của cả đội trong editor) mới ghép thành vòng từ cuối 2025 và mỗi mảnh đều có hãng model sở hữu bản tương đương. Kết luận này sai nếu, trong 12 tháng tới, Cursor giữ được hoặc tăng doanh thu và số khách doanh nghiệp trong khi đẩy người dùng sang model riêng (Composer/Grok) và bắt trả thêm cho Claude/GPT (khi đó lớp bọc là dày, vì khách ở lại vì Cursor chứ không vì model bên trong). Kết luận cũng sai theo chiều ngược lại nếu khách doanh nghiệp bỏ Cursor hàng loạt ngay khi mất model OpenAI hoặc bị tính thêm phí Claude (khi đó lớp bọc là mỏng).**

---

## §4 Dự đoán (6–12 tháng tới, tới khoảng 11/2027)

### Dự đoán 1: Cursor sẽ đổi model mặc định sang model “nhà” và biến Claude/GPT thành gói phụ trả thêm

- **Dự đoán:** Trước 11/2027, chế độ **Auto (mặc định) của cả gói Teams và Enterprise sẽ chạy chủ yếu trên Composer/Grok**, và sẽ có ít nhất một bản Composer mới train trên hạ tầng compute của SpaceX/xAI. Claude và GPT còn đó nhưng chỉ là lựa chọn trả thêm theo giá API, giống cách gói cá nhân đang làm từ 10/2026.
- **Dựa trên lớp:** đầu tư vào lớp bền **1b (model tự train) + 5 (dữ liệu hành vi)**, và chủ động bỏ lớp **1a (bán lại model frontier của hãng khác)**, vì lớp này là loại một và giờ còn là của đối thủ.
- **Lập luận:** đi tiếp theo đúng chuỗi nước đi ở §1: Supermaven (11/2024), Composer (10/2025), Composer 2 (3/2026), X Subscription chỉ có Grok ở gói thấp (10/2026). Thêm việc OpenAI cắt nguồn (8/2026) đã cho thấy lớp 1a không chủ động được. Khi chạy, CEO cũng nói muốn cùng SpaceX “scale up Composer” ([CNBC](https://www.cnbc.com/2026/04/21/spacex-says-it-can-buy-cursor-later-this-year-for-60-billion-or-pay-10-billion-for-our-work-together.html)).
- **Kiểm được bằng:** trang [docs/models](https://cursor.com/docs/models) và [pricing](https://cursor.com/pricing). Dự đoán sai nếu Auto của gói Teams vẫn ưu tiên Claude, hoặc Cursor bỏ hẳn phụ phí cho model bên thứ ba.

### Dự đoán 2: Mở rộng mạnh lớp quy trình cho cả đội, bán theo đội chứ không theo dev

- **Dự đoán:** Graphite và Bugbot sẽ gộp thành một sản phẩm **review và merge mang thương hiệu Cursor**, bán kèm gói Teams. Agent cloud sẽ được giao việc từ công cụ quản lý công việc của đội (ticket/issue) và tự tạo PR, review rồi chờ người duyệt.
- **Dựa trên lớp:** lớp **3 (quy trình)** và **4 (chỗ đứng hằng ngày)**, đúng hai lớp tạo lực giữ mạnh nhất khi dùng theo đội (§3, Bậc 1).
- **Lập luận:** lực **thói quen** của dev dùng một mình rất yếu (§2), nên người dùng cá nhân dễ chạy sang Claude Code. Cách duy nhất để tăng lực giữ là khoá vào quy trình của cả đội. Hai thương vụ gần nhất trước SpaceX đều thuộc quy trình: Koala (đội enterprise, 7/2025) và Graphite (12/2025) ([TechCrunch](https://techcrunch.com/2025/12/19/cursor-continues-acquisition-spree-with-graphite-deal/)).

---

## §5 AI log

**Công cụ dùng:** Claude Code (model Claude Opus 5.5) chạy trong VS Code, có công cụ tìm kiếm web, đọc trang web và chạy lệnh `curl`.

| Việc | AI hay tôi? | Kiểm lại thế nào |
|---|---|---|
| Chọn sản phẩm (Cursor) | AI đề xuất, tôi đồng ý | Kiểm đủ 3 điều kiện của đề: AI là lõi; có hơn 3 nước đi với nguồn có ngày; có review thật (Trustpilot, Reddit, blog dev) |
| Tìm và tổng hợp các nước đi (timeline) | AI | AI đọc trang Wikipedia rồi **mở lại các nguồn gốc** (blog Cursor, CNBC, TechCrunch) để kiểm ngày. Chạy `curl` kiểm từng link: link cursor.com, CNBC, CIO, OpenAI, Anthropic trả về 200; TechCrunch, Bloomberg, NYT trả về 403 vì chặn bot, nhưng đọc được nội dung TechCrunch qua công cụ đọc web |
| Phát hiện và loại thông tin sai | AI | Loại 3 chỗ sai hoặc lệch giữa các nguồn: (1) aibase.com viết “mua Supermaven giá 2,5 tỷ USD”, sai, 2,5 tỷ là định giá Anysphere; (2) một nguồn ghi ngày gọi vốn Series D là 14/10/2025, đa số nguồn ghi 13/11/2025; (3) The Inference ghi OpenAI báo cắt ngày 30/10, trong khi CNBC ghi 28/8/2026, nên tôi dùng CNBC |
| Điều **chưa kiểm được** | Ghi rõ trong memo | Việc OpenAI có thật sự cắt model ngày 12/11/2026 hay không: chưa thấy nguồn xác nhận sau ngày đó, nên memo chỉ ghi “đề xuất ngày 12/11”. Số liệu khảo sát JetBrains 2026 chỉ có ở nguồn thứ cấp (ADTmag) nên đã ghi rõ. Phần “Claude Code chạy trong GitHub” lúc đầu ghi là giả định, sau đó **đã thay bằng link docs chính thức** (kiểm bằng `curl`, trả về 200) |
| Viết câu JTBD, chọn nhóm người dùng | AI viết nháp, **tôi đã soát lại** | Đối chiếu với mẫu “Khi…, tôi muốn…, để…” và yêu cầu “viết theo việc, không theo tính năng” |
| Bốn lực và lực mạnh nhất | AI viết nháp, **tôi đã soát lại** | Mỗi lực đều có link dẫn chứng hoặc ghi rõ giả định |
| Bóc 8 lớp và gắn nhãn loại một/loại hai | AI viết nháp, **tôi tự hỏi lại câu “model ngày mai” cho từng lớp** | Kiểm để không phải lớp nào cũng “bền”: có 3 lớp loại một, 1 lớp ghi là rủi ro, 1 lớp “bền nhưng đang mòn” |
| Kết luận độ dày và vế “sai nếu” | AI viết nháp, **tôi quyết định** | Vế “sai nếu” phải đo được (doanh thu, số khách doanh nghiệp khi bị đẩy sang model riêng) |
| Dự đoán | AI viết nháp, **tôi quyết định** | Mỗi dự đoán trỏ về một lớp ở §3 và một nước đi hoặc lực ở §1/§2, có cách kiểm sai |
| Bổ sung phản biện cho nhãn lớp 4 và 1b (§3, Bậc 2) | AI viết | Viết lý lẽ phản bác cho hai nhãn dễ tranh cãi nhất và giải thích vì sao vẫn giữ nhãn. Tôi đọc lại và đồng ý |
| Dùng thử sản phẩm | **Tôi** | Tôi dùng Cursor thường xuyên, nên đối chiếu được phần bóc lớp (Tab, agent, xem diff, chọn model) với trải nghiệm thật |
| Đọc review 1–2 sao | **Tôi** | Tôi tự đọc review trên Trustpilot và Reddit r/cursor để đối chiếu với phần “nỗi lo” ở §2 |
| Soát chéo nhãn với bạn cùng bàn | **Chưa làm** | Ghi rõ là chưa soát chéo, nên các nhãn ở §3 hiện chỉ là phán đoán của tôi cùng phần phản biện AI viết |
