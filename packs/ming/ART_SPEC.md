# 大燕帝國素材包：美術設定檔

換圖片模型、或隔一陣子要補圖時，照這份做，畫風才會一致。

## 分工
- 角色立繪：ChatGPT 畫（已用皇帝測試，五個表情一致性良好）
- 背景：Gemini 畫（對比比 ChatGPT 的背景好，角色站在前面比較突出）
- 去背、轉 WebP、命名、放進專案：Claude

## 畫風（待確認）
皇帝標準圖用的畫風句子，請補在這裡：

    [畫風：待填]

備選：
- 日系動漫：High-quality Japanese anime visual novel illustration style, inspired by Ming dynasty aesthetics, delicate linework, soft cinematic lighting, refined color harmony.
- 半寫實：Chinese historical visual novel art, semi-realistic digital painting, clean lineart, rich warm colors, soft cinematic lighting, Ming dynasty aesthetic.

## 規格
- 立繪：直式 2:3（1024x1536），大腿以上，正面站立置中，純綠 #00FF00 背景，角色身上不要有綠色。去背後存 WebP（透明）。
- 背景：橫式 16:9，不含人物與文字，畫面中下方留出空地給角色站。存 WebP。
- 位置：left / center / right。
- 表情：neutral、happy、angry、sad、surprised。

## 檔案位置
- `characters/<角色代號>/<表情>.webp`
- `backgrounds/<背景代號>.webp`
- 清單見 `manifest.json`，說話風格見 `npc_style.md`

## 立繪提示詞（標準圖）
    Create a character sprite for a visual novel.
    Style: [畫風]

    Character: [角色外貌描述，見下]

    Expression: calm, natural, neutral.

    Composition: vertical 2:3, front-facing, standing, shown from mid-thigh up, centered with margin around.
    Background: flat pure green (#00FF00), no shadows or gradients, no green on the character.
    No text, no watermark.

## 表情差分提示詞（在同一個對話裡，附上標準圖）
    Using the attached reference image, recreate the EXACT SAME character.
    Keep unchanged: face shape, eyes, eyebrows, facial hair, hair, headwear, clothing design and colors, body proportions, pose, art style, and the composition (vertical 2:3, front-facing, mid-thigh up, centered).
    Only change the facial expression to: [表情]
    Background: flat pure green (#00FF00), no shadows or gradients, no green on the character. No text, no watermark.

表情詞：
- happy: A genuine warm smile, cheerful eyes, naturally joyful expression.
- angry: A visibly displeased expression, slightly furrowed eyebrows, intense eyes, restrained anger.
- sad: A sorrowful expression, slightly lowered eyebrows, softened eyes, subtle sadness.
- surprised: A surprised expression, widened eyes, slightly raised eyebrows, slightly parted lips.

## 背景提示詞
    Create a background illustration for a historical Chinese visual novel.
    Style: [畫風]

    Location: [場景描述，見下]

    Composition: wide landscape 16:9, viewed from the front at standing eye level, with open floor space in the center and lower part of the frame where a character will be placed. No people, no text, no watermark.

## 角色外貌（固定描述）
- emperor 燕景帝・李承乾（54歲）：A distinguished 54-year-old Chinese emperor with a mature, commanding look. Broad oval face, strong features, slightly thick eyebrows, deep dark brown eyes, neatly trimmed black mustache and short beard with gray streaks at the temples. Black hair in a traditional Ming-inspired style under a formal imperial crown. He wears a golden imperial dragon robe with intricate embroidery and red-gold accents. He conveys authority, intelligence and paternal dignity.
- empress 周皇后（49歲）：An elegant 49-year-old Chinese empress with a graceful and dignified look. Refined oval face, delicate features, gentle dark brown eyes, naturally arched eyebrows, calm mature expression. Long black hair in an elaborate Ming-inspired hairstyle adorned with golden hair ornaments and jade accessories. She wears a luxurious empress robe in rich crimson and deep gold with subtle floral embroidery. She conveys maternal warmth, intelligence, elegance and royal authority.
- crown_prince 太子・李承睿（30歲）：A handsome 30-year-old Chinese crown prince with a mature, composed look. Well-proportioned oval face, refined masculine features, straight eyebrows, calm dark brown eyes. Long black hair neatly arranged in a Ming-inspired style under an elegant golden crown. Tall, upright, slender athletic build. He wears a luxurious dark crimson crown prince robe with subtle golden dragon and cloud embroidery. He conveys intelligence, responsibility and royal confidence.
- eldest_princess 大皇女・李明珠（28歲）：A beautiful 28-year-old Chinese imperial princess with a confident, graceful look. Delicate oval face, refined feminine features, expressive dark brown eyes, naturally elegant eyebrows. Long black hair in an elaborate Ming-inspired noblewoman hairstyle with golden hairpins and pearl ornaments. She wears an elegant gown in soft rose red, ivory white and subtle gold with delicate floral embroidery. She conveys intelligence, confidence, charm and noble elegance.
- young_princess 二皇女・李明月（10歲）：An adorable 10-year-old Chinese imperial princess with a youthful, innocent look. Small round face, soft childlike features, large expressive dark brown eyes, soft eyebrows. Long black hair in a Ming-inspired children's hairstyle with two neat decorative sections and small floral hair ornaments. She wears an age-appropriate princess dress in soft pink, pale lavender and ivory with delicate floral embroidery. She must keep a child's face and body. She conveys innocence, curiosity and playfulness.

## 背景場景描述
- wangfu_hall：A magnificent reception hall inside a wealthy Ming-inspired Chinese prince's residence, elegant dark wooden architecture, red pillars, intricate golden decorations, traditional Chinese furniture, spacious interior, luxurious yet dignified atmosphere.
- wangfu_study：An elegant private study inside a Ming-inspired Chinese prince's residence, traditional wooden bookshelves, ancient books, calligraphy scrolls, a large wooden desk, inkstone, brush holders, warm natural lighting, peaceful scholarly atmosphere.
- wangfu_garden：A beautiful traditional Chinese residence garden, a small ornamental lake, elegant pavilions, stone pathways, flowering trees, traditional Chinese landscaping, peaceful autumn atmosphere.
- wangfu_training：A spacious martial training courtyard inside a Ming-inspired Chinese prince's residence, traditional archery targets, wooden weapon racks, stone flooring, open training space, bright natural lighting.
- palace_hall：A grand imperial audience hall in a prosperous Ming-inspired Chinese dynasty, an imposing golden imperial throne, magnificent red pillars, intricate golden dragon decorations, symmetrical composition, majestic atmosphere. （已完成）
- imperial_study：A refined private imperial study inside a Ming-inspired Chinese palace, a large traditional wooden desk, neatly arranged memorials, ancient books, calligraphy scrolls, elegant imperial decorations, warm lantern lighting, solemn atmosphere.
- empress_palace：An elegant private residence of an empress in a Ming-inspired Chinese imperial palace, refined traditional furniture, silk curtains, delicate floral decorations, elegant wooden screens, warm soft lighting, luxurious yet welcoming atmosphere.
- yanjing_street：A prosperous ancient Chinese imperial capital street inspired by the Ming Dynasty, traditional wooden shops, tea houses, merchants' stalls, stone-paved street, colorful shop signs without readable text, lively commercial atmosphere.
- night_palace_walk：A quiet Ming-inspired palace corridor at night, high crimson walls, glowing red paper lanterns hanging under dark eaves, moonlight on stone tiles, serene and mysterious atmosphere.

## 進度
- 背景：palace_hall 完成
- 立繪：emperor 五個表情完成
