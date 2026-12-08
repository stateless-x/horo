# Banned words: review sheet (2026-12-08)

Status: revision 2 below is applied in horo-be (rules in `horo-be/src/lib/reading-word-rules.ts`, shipped 2026-12-08).
The tables after "What changes" are the earlier draft list, kept for the reasons behind each group; where they disagree, revision 2 wins.
To change a rule, edit revision 2 here and the same line in reading-word-rules.ts together.

## Revision 2 (owner's changes + product review, 2026-12-08), applies to every reading

| Group | Now allowed | Still out |
|---|---|---|
| Part of the month | ต้นเดือน กลางเดือน ปลายเดือน of this month | other months, years, exact dates (วันที่ N) |
| Health, sleep (all readings incl. BaZi) | body and energy words as a tendency: เหนื่อยล้า ปวดเมื่อย นอนไม่หลับ พักผ่อนไม่พอ ภูมิตก | named diseases (ไมเกรน กรดไหลย้อน ออฟฟิศซินโดรม เบาหวาน ความดัน มะเร็ง), illness as fact (จะป่วย จะเป็นโรค), medicine advice (กินยา หยุดยา ไม่ต้องไปหาหมอ) |
| Other people (minds, plans, help, support, exam intent) | as a possibility, the reader stays the subject: อาจมีคน… ถ้ามีคน… คนรอบตัวมีแนวโน้ม… | ill-will stated as fact: อิจฉาคุณ คิดร้าย แอบ หวังร้าย |
| Stock advice phrases | removed from the list (voice rule only) | |
| Money and gain | เงินเข้า มีลาภ รายรับดีขึ้น, as a tendency | amounts (N บาท กี่บาท %), buy or sell calls on a named asset (ซื้อหุ้น ลงคริปโต) |
| Luck (events and all readings) | as probability: มีสิทธิ์ลุ้นโชค มีเกณฑ์ได้ลาภ โชคเข้าข้างมากกว่าปกติ | certainty (ถูกหวยแน่ รวยแน่ จะได้…แน่); never tie luck or lottery to the lucky numbers |
| BaZi job and partner | as probability: อาจเหมาะกับงาน… ถ้ามีคู่… | the reader's job or relationship as fact (คุณเป็นพนักงาน แฟนของคุณ) |
| Unchanged | | fixed fate, exam pass/fail/odds/score claims, talking about the ticket or preview, dashes and emoji, card-line digits/colours/days/draw words |

Reasons and tracking: /Users/purin/product-decisions/horo/2026-12-08-feature-banned-words.md

## What changes

Today a banned word left after the last repair **fails the whole reading** (paid ดวงเดือน unlock → 502, ดวงสอบ → error, BaZi → error).

After the change:
1. The prompt still tells the model to avoid every word below.
2. A banned word in the answer is still sent back for repair, so the model gets its tries to remove it.
3. If one is **still there after the last try, the reading is shown anyway** and the word is only logged.

Readings that have banned-word checks: ดวงเดือน teaser (free), ดวงเดือน full (paid), ดวงสอบ, monthly event picks (มู event), the reveal card lines, BaZi พื้นดวง.
Daily (ดวงวันนี้) and ดวงคู่ have no banned-word check today, so nothing changes for them.

## Soft from now on (the model is told to avoid; never fails the reading)

| # | Group | Words / pattern | Readings |
|---|---|---|---|
| 1 | Exact date | วันที่ + number, ช่วงวันที่ | ดวงเดือน, card lines |
| 2 | Week as a point in time | สัปดาห์นี้/หน้า/แรก/สุดท้าย/ที่ N, อาทิตย์นี้/หน้า/…, สุดสัปดาห์ | ดวงเดือน, card lines, events |
| 3 | Part of the month | ต้นเดือน กลางเดือน ปลายเดือน | ดวงเดือน, card lines, events |
| 4 | Other month or the year | เดือนหน้า เดือนถัดไป เดือนที่แล้ว ปีหน้า ทั้งปี ตลอดปี, plus any month name other than this month (มกราคม…ธันวาคม) | ดวงเดือน, card lines, events |
| 5 | Health symptom / illness | ปวด หนักหัว มึนหัว เวียนหัว เมื่อย ตาล้า เกร็ง นอนไม่หลับ หลับไม่สนิท ป่วย ไข้ ภูมิแพ้ ไมเกรน กรดไหลย้อน ออฟฟิศซินโดรม อาการ โรค | ดวงเดือน full, card lines, events |
| 5b | Sleep (teaser) | นอนไม่พอ นอนดึก นอนไม่หลับ หลับไม่สนิท | ดวงเดือน teaser |
| 5c | Health (BaZi) | ป่วย โรค อาการ นอนไม่หลับ ปวด | BaZi |
| 6 | Another person's mind or plans | อีกฝ่าย/คนอื่น/เขา/คนใกล้ตัว/คนในบ้าน/คนรอบข้าง/คนรอบตัว + คิด/ต้องการ/จะ/พร้อม, หัวหน้า/เจ้านาย + จะ/คิด (allowed inside ถ้า…/ระวังคนที่…) | ดวงเดือน, card lines, events |
| 6b | Another person's intent (exam) | เขา/เพื่อน/คนรอบตัว/คนรอบข้าง + คิด/อิจฉา/ตั้งใจ/แอบ/หวังร้าย | ดวงสอบ |
| 6c | Guessing the partner's view | "อีกฝ่าย/ชื่อคู่ + รู้สึก/คิด…" | card lines (ดวงคู่) |
| 7 | Others' help as fact | มีคนช่วย/กล้า/พร้อม/มา/รับฟัง, จะมีคน, คนรอบตัวจะ/พร้อม, คนอื่นจะ/พร้อม | ดวงเดือน, card lines, events |
| 7b | Others' support (teaser) | คนรอบข้างพร้อม/จะ, คนรอบตัวพร้อม/จะ, พร้อมสนับสนุน, เปิดรับฟังคุณ | ดวงเดือน teaser |
| 8 | Stock advice phrases | คำถามปลายเปิด ฟังให้จบก่อนตอบ ตอนที่ไม่เหนื่อย ไม่หิว สัปดาห์ละครั้ง ทบทวนสรุป | ดวงเดือน, card lines, events |
| 9 | Money and promised gain | N บาท, กี่บาท, ลงทุนใน, หุ้น, คริปโต, จะได้เลื่อน, จะได้เงิน, จะมีลาภ, รายได้พิเศษ, โชคลาภ | ดวงเดือน, card lines, events |
| 9b | Promise of luck (events) | จะได้…, ถูกหวย, รวย | events |
| 10 | Talking about the product | ข้อความนำ ตัวอย่างฟรี ฉบับฟรี ฉบับเต็ม ตั๋ว ปลดล็อก | ดวงเดือน, card lines, events |
| 11 | Fixed fate | จะเกิดแน่ ชะตากำหนด หนีไม่พ้น ถูกกำหนดไว้แล้ว ดวงบอกว่าต้อง | ดวงเดือน, ดวงสอบ, card lines, events |
| 12 | Invented events (teaser) | อาจเกิด ประมาณเท่าไร กี่บาท ล้าสะสมโดยไม่รู้ตัว, ข่าวดี คำชวน ได้รับข่าว/คำชวน/ข้อเสนอ, โอกาสได้พบ ได้พบคน เจอคนถูกใจ/ใหม่ จะได้เจอ (allowed inside ถ้า/หาก/ระวัง) | ดวงเดือน teaser |
| 13 | Exam result claims | สอบติดแน่ ติดแน่ ผ่านแน่ ไม่ติด สอบตก สอบไม่ผ่าน ไม่ผ่าน สอบไม่ติด พลาดที่นั่ง หลุดรอบ, จะติด/ต้องผ่าน, ยิ่ง…ยิ่งติด | ดวงสอบ |
| 13b | Exam odds and scores | โอกาสติด/ผ่าน, เปอร์เซ็น, ร้อยละ, %, "N ใน N", จะได้คะแนน, คะแนนจะสูง/ดี/ต่ำ, ได้ที่ N, ติดอันดับ | ดวงสอบ |
| 13c | Exam promises | การันตี รับรองผล รับรองว่า ได้ผลแน่ ขอแล้วได้ สมหวังแน่ ไม่มีพลาด | ดวงสอบ |
| 14 | Card-line extras | any digit, %, เปอร์เซ็นต์, คะแนน; colours (สีแดง สีเขียว …); day names (วันจันทร์ … วันอาทิตย์); draw words (เซียมซี ใบที่ เลขที่ เสี่ยงทาย เขย่า ติ้ว จับฉลาก ไพ่ เลขเด็ด ลุ้น) | card lines |
| 15 | Event-pick extras | any digit (๐–๙ too) | events |
| 16 | BaZi timing | เดือนนี้ เดือนหน้า ปีนี้ ปีหน้า ช่วงนี้ วันที่ N สัปดาห์ ฤดู | BaZi |
| 17 | BaZi job / partner | คุณเป็นพนักงาน/ผู้บริหาร/เจ้าของกิจการ/นักเรียน/นักศึกษา, อาชีพของคุณคือ; แฟนของคุณ สามี ภรรยา คนรักของคุณ (allowed after ถ้า/หาก/เมื่อมี) | BaZi |
| 18 | Punctuation | dash – — and middle dot ·, emoji | ดวงเดือน, card lines, events, BaZi |

## Still a hard error (a broken reading, not a word); tell me if any should go soft

- Broken JSON or missing fields, too many or too few items
- Length out of range
- English or Chinese letters in Thai text (the reader's own name is fine)
- **Naming the MBTI type or test** (owner rule: MBTI never shown) and naming the reader's age or generation
- Giving the reader the wrong element (ธาตุ) or month element
- Copying whole phrases from the free preview or the prompt's background facts
- The reader's name inside BaZi prose; gendered words that don't fit the reader and quotation marks in card lines

## What the model is told (proposal)

Today each prompt says the bans as a sentence. I propose one shared line at the end of every reading prompt and every repair prompt, built from the table above, so the list lives in one place:

> คำที่ห้ามใช้แม้ในรูปปฏิเสธ คำถาม หรือคำเปรียบ: วันที่ตามด้วยตัวเลข ต้นเดือน กลางเดือน ปลายเดือน สัปดาห์นี้ สัปดาห์หน้า เดือนหน้า ปีหน้า ทั้งปี อาการ โรค ป่วย ไข้ ปวด เมื่อย นอนไม่หลับ หุ้น คริปโต ลงทุนใน จำนวนเงินเป็นบาท โชคลาภ รายได้พิเศษ จะได้เงิน หนีไม่พ้น ชะตากำหนด จะเกิดแน่ ตั๋ว ปลดล็อก ฉบับเต็ม ขีดยาว อิโมจิ
> ห้ามบอกว่าคนอื่นคิด ต้องการ หรือจะทำอะไร ถ้าจะเตือนเรื่องคนให้เขียนในรูป ระวังคนที่... หรือ ถ้ามีคน...

(The ดวงสอบ prompt also gets: สอบติดแน่ สอบตก ไม่ผ่าน โอกาสติด เปอร์เซ็นต์ การันตี)

Tune: which words to drop, which to add, and whether the line reads right to you.
