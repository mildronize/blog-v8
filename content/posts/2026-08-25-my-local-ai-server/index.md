
Blog การทำ local AI Server ฉบับจากศูนย์

สวัสดีครับ บทความนี้ผมอุทิศให้กับคนที่ต้องการจะเอา Model LLM มารันบน Local รวมถึงเป็นบันทึกสำหรับตัวผมเองด้วย กระบวนการคิด ต่างๆ และการทำงานร่วมกับ AI

แน่นอนว่า เราต่างเอา Local LLM มาทดแทน ของ Cloud Model  ด้วยเหตุผลใหญ่ๆ 
1. เรื่อง Privacy แน่นอน การใช้ Cloud Model เราไม่รู้ว่าเค้าเอา Data ไปทำอะไรหรือเปล่า จริงมั้ย
2. อิสระกับการนำไปใช้ เช่น ไม่อยากถูก Sensor จากการนำไปใช้

ส่วนเรื่องราคาในเวลาปัจจุบันนี้ ผมยังไม่เห็นความคุ้มค่าใดๆ เอามาค่าการลงทุนอุปกรณ์ Hardware เช่น GPU โดยที่ยังได้ประสิทธิภาพเท่ากับที่เราใช้บน Cloud โดยที่ไม่พิจารณา 2 เหตุผลใหญ่ๆ ข้างบนนี้

โครงสร้างของ Blog นี้จะค่อนข้างยาว ลองเลือกจากหัวข้อที่สนใจแทน ส่วนใครจะอ่านจากแรกสุดก็ได้ครับ

1. กำหนดเป้าหมายที่ต้องการ
2. เลือกการ์ดจอ และ Model 
3. ทดสอบการ์ดจอจริงใน การ์ดจอเช่า (Cloud GPU)
4. ทดสอบกับสภาพแวดล้อมจริง เช่น  Claude Code
5. ซื้อการ์ดจอ และประกอบคอม Homelab
6. ติดตั้ง AI Server สำหรับ LLM และ ComfyUI บน Homelab
7. สรุป

# กำหนดเป้าหมายที่ต้องการ

เอาล่ะ มาลองดูหัวข้อแรก แน่นอนเป้าหมายของแต่ละคนในการทำ Local LLM ไม่เหมือนกัน ผมเลยต้อ
กำหนดเป้าหมายของตัวเองก่อน รวมถึงงบที่จำกัดด้วย 5555

ถ้าใครที่ติดตาม Homelab กับ AI Workflow Series ในเพจ Thaitype จะเห็นว่าผมมี pc 2 เครื่อง ก็คือ 

1. เครื่อง Agent จะคือเป็น Farm ของพวก Agent ต่างๆ เช่น Claude Code โดยที่จะเน้นไปทาง Cloud Model
2. เครื่อง prod จะเป็น production app ที่จะเป็นพวกสิ่งที่ Agent สร้างขึ้นมา เช่น แอพ money หรือ พวก Fleet Console ทำหน้าที่ควบคุม Agent จากศูนย์กลาง 

โดยโจทย์ของผมก็คือ ในเครื่อง Prod จะไม่มี Agent ที่เป็น Cloud Model มารันเลย เพราะอาจจะมี secret หรือ Sensitive Data โดยที่ผมไม่อยากให้ Cloud Model เห็น

ดังนั้น ผมเลยอยากจะใช้ Local Model มารันที่เครื่อง Prod ที่คอยเป็นลูกน้องให้กับ Cloud Model ที่เก่งกว่า เช่น Opus/Sonnet

ดังนั้นโจทย์ของผมก็คือ Model ที่จะเอามารันบน Local จะต้องไม่ฉลาดเกินไป หรือ ฉลาดน้อย และบวกกับงบที่จำกัด เลยต้องหาจุดสมดุล ระหว่างราคา และประสิทธิภาพของ Model ที่ได้

ผมเลยตั้งโจทย์ก็คือว่า นอกจาก Model จะต้องฉลาดประมาณนึงแล้ว ความเร็วของจะต้องไม่ต่ำกว่า 50 tok/s เพราะไม่งั้นจะเอามาใช้กับ Agentic coding tool ได้ดี

อีกสาเหตุนึงการที่ Model ที่ไม่ได้ฉลาดมากต้องทำงานเร็ว เพราะต้องมีพื้นที่เหลือให้ทำ Harness ดัวย เช่นต้องไปอ่านคู่มือ หรือ Standard ในการทำงาน

อีกเหตุผลอีกข้อนึง คือการรัน Comfy UI สำหรับทำ Local Image Generation และของแถมจริงๆ คือไว้เล่มเกม ( 5555 ถึงแม้จะไม่มีเวลาเล่นก็ตาม) และแน่นอน ถ้าคุณจะทำแค่ Local LLM Server คุณจะมีตัวเลือกเยอะมาก 

แต่ถ้าจะรัน Comfy UI ด้วยนั้น คำตอบก็คือ ต้องเลือก Nvidia GPU อย่างเลี่ยงไม่ได้ เพราะปัญหาน้อยสุด แต่ข้อเสียก็คือ อย่างแพงงงงง 5555 

เอาละ มาสรุปกัน ผมอยากใช้ลงทุนการ์ดจอใหม่ ด้วยเหตุผล 3 ข้อ
1. ทำ Local LLM
2. สร้างรูปด้วย Comfy UI
3. เล่นเกม 

เอาละ ไปกันต่อ

## เลือกการ์ดจอ และ Model

พอได้เป้าหมายแล้ว คำถามถัดมาคือ แล้วจะซื้อการ์ดอะไรดี

ตอนแรกผมคิดง่ายๆ ว่า ก็หาการ์ดที่ VRAM เยอะๆ สิ แล้วยัด Model ใหญ่ๆ เข้าไป จบ

แต่พอเริ่มหาข้อมูลจริงๆ ปรากฏว่ามันไม่ง่ายขนาดนั้น 5555

### ตลาดตอนนี้มันบ้ามาก

เรื่องแรกที่ต้องรู้ก่อนคือ **ตอนนี้แรมแพงกว่าการ์ดจอต่อ GB**

DDR5 64GB (2x32) ที่ JIB ลิสต์ไว้ 21,900 บาท บางร้านขึ้นไป 37,590 และของหมด สาเหตุคือผู้ผลิต DRAM ย้ายกำลังผลิตไปทำ HBM ให้ AI datacenter กันหมด นักวิเคราะห์คาดว่าจะไม่คลี่คลายจนถึงปลายปี 2027

ส่วนการ์ดจอก็ไม่รอด RTX 5060 Ti 16GB ขึ้นราคา 39% ในสองเดือน จาก $569 เป็น $804 (ราคาไทยที่ผมเจอคือ 25,000–30,000) เพราะ NVIDIA ตัดกำลังผลิตรุ่น VRAM สูงลง 30-40%

ส่วน RTX 5090 ที่ผมเช็คได้คือ **180,000 บาท** ครับ 5555 ตัดทิ้งได้เลย

### แล้วทำไมถึงเป็น 5060 Ti 16GB

ผมไล่ดูมาหลายตัว

**RTX 3090/4090 มือสอง** — VRAM 24GB bandwidth 936 GB/s น่าสนใจมาก แต่หายาก ไม่มีประกัน และการ์ดผ่านงานหนักมา 5-6 ปี ผมตัดออกเพราะจะเอามารันยาวๆ

**Radeon AI PRO R9700 32GB** ที่ 60,000 — ตัวนี้น่าสนใจจริง VRAM 32GB ได้ Q5 สบายๆ แต่พอมาดูเรื่อง ComfyUI แล้วต้องยอมแพ้ ROCm ยังตามหลัง CUDA อยู่ xformers รองรับแค่ระดับ experimental และช้ากว่า 4090 ราว 25-40%

**5060 Ti สองใบ** — 32GB เหมือนกัน แต่พอราคาการ์ดขึ้นมาที่ 25,000-30,000 ต่อใบ รวมทั้งเครื่องแตะ 93,000 ซึ่งเกินงบไปไกล

สุดท้ายเลยจบที่ **5060 Ti 16GB ใบเดียว** ครับ ไม่ใช่เพราะมันดีที่สุด แต่เพราะมันเป็นตัวเดียวที่ผ่านทั้งสามข้อ — LLM ได้, ComfyUI ได้, เล่นเกมได้ ในงบที่ผมรับไหว

### ทีนี้มาถึงเรื่อง Model

ตรงนี้แหละที่ผมเสียเวลาไปเยอะ เพราะเข้าใจผิดตั้งแต่แรก

ผมคิดว่าเกณฑ์เลือก Model คือ "ไฟล์กี่ GB" ถ้าไฟล์เล็กกว่า VRAM ก็จบ

**ผิดครับ** เกณฑ์จริงคือ **KV cache มันโตยังไง**

ลองดูตัวที่ผมเล็งไว้แล้วตกรอบ

**gpt-oss-20b** — น้ำหนัก 12GB ฟังดูพอดีเป๊ะกับ 16GB แต่พอไปดู KV cache มันกิน ~0.2GB ต่อ 8K tokens แปลว่าถ้าจะเอา context 128K ต้องการ VRAM ราว 21.7GB เกินการ์ดไปไกล

เว็บที่ทดสอบมาบอกตรงๆ ว่าการ์ด 16GB ควรใช้ context แค่ **8K** เท่านั้น ซึ่ง... 8K ทำอะไรได้ครับ 5555 session จริงของผมที่รัน Claude Code แตะ 86,000 tokens

**Gemma 4 26B-A4B** — ตัวนี้มี QAT ซึ่งเป็นข้อได้เปรียบจริง คือมันเทรนมาให้เป็น 4-bit ตั้งแต่แรก ไม่ต้องมาบีบทีหลัง และเร็วที่สุดในกลุ่มที่ 83.9 tok/s

แต่พอดู MCPMark (วัดความสามารถด้าน tool use) ได้ 18.1 เทียบกับ Qwen3.6 ที่ 37.0 คือต่างกันสองเท่า ในเรื่องที่ผมสนใจที่สุดพอดี บวกกับ KV cache ที่ 256K ต้องการ 23GB ก็ไปไม่รอด

**Qwen3-Coder-Next 80B** — มีคนแนะนำมา แต่พอไปดูสเปกจริง Unsloth ระบุว่าต้องการ RAM+VRAM รวมกัน **มากกว่า 45GB** มี receipt บน RTX 5080 16GB + RAM 64GB ได้ generation แค่ 28.9 tok/s

ผมมีแรม 32GB ครับ 5555 ข้ามไป

### แล้วทำไม Qwen3.6-35B-A3B ถึงรอด

ตัวนี้ต่างจากชาวบ้านตรงสถาปัตยกรรม

LLMKube แกะมาให้ดู มันมี 40 layer เรียงเป็นแพทเทิร์น `3 × (Gated DeltaNet → MoE) + 1 × (Gated Attention → MoE)` ผลคือ

**มีแค่ 10 จาก 40 layer ที่สร้าง KV cache** และแต่ละ layer มีแค่ 2 KV heads

ทำให้ per-token KV footprint เล็กกว่าโมเดล attention ล้วนราว **30 เท่า**

ตัวเลขจริงที่ผมวัดได้ทีหลัง — KV cache ที่ context 98,304 tokens กินแค่ **990 MiB** ครับ ไม่ถึง 1 GB

เทียบกับ gpt-oss ที่ 128K ต้องการ 21.7GB นี่คือคนละโลกกันเลย

### เรื่อง offload ที่ผมเข้าใจผิดมาตลอด

ตอนแรกผมเชื่อว่าทางออกของการ์ดเล็กคือใช้ `--n-cpu-moe` ดัน expert ไปนอนบนแรมเครื่อง เพราะเห็นเคสที่คนรัน Q4_K_XL บนการ์ด 16GB แล้วได้ 69.7 tok/s

ผมเลยคิดว่าต้องซื้อแรมเพิ่มเป็น 64GB ด้วย

พอไปไล่ดู PR ต้นทางใน llama.cpp ถึงรู้ว่าเข้าใจผิดครับ

PR #18934 มี sweep ให้ดูชัดเจน — **เมื่อโมเดลใส่ VRAM ได้อยู่แล้ว ยิ่ง offload ยิ่งช้าลงทางเดียว**

| `n-cpu-moe` | GLM-4.5-Air | gpt-oss 120B |
|---|---|---|
| 8 | 60.84 t/s | 95.96 t/s |
| 16 | 48.25 | 70.42 |
| 32 | 32.84 | 44.80 |
| 64 | 25.08 | 40.87 |

แล้วเคส "เร็วขึ้น 5 เท่า" ที่คนชอบอ้างล่ะ?

PR #15952 รัน Qwen3-30B-A3B Q3_K_M ขนาด 13.70 GiB บน RTX 5070 **12GB** ได้ 11.09 t/s พอใส่ `--n-cpu-moe 12` กระโดดเป็น 54.04

แต่นั่นคือ**การกู้จากสภาพพัง** ไม่ใช่การเร่งความเร็ว เพราะ 13.70 GiB ใส่ 12GB ไม่ลง ไดรเวอร์ NVIDIA บน Windows เลยแอบสลับหน้าข้าม PCIe มั่วๆ พอสั่ง flag ก็แค่ไปบอกมันว่าตัวไหนควรอยู่ไหน

เส้นโค้งจริงเป็น **รูปตัว V** ไม่ใช่เส้นขึ้น โจทย์คือหา "ค่าน้อยที่สุดที่ยังใส่ได้" ไม่ใช่ offload ให้เยอะที่สุด

และ LLMKube ก็ยืนยันบน 5060 Ti โดยตรง — Qwen3.6-35B-A3B เปิด `--cpu-moe` ได้ 21.7 tok/s **ปิดได้ 107.8**

**สรุปคือไม่ต้องซื้อแรม 64GB ครับ** ประหยัดไปหลักหมื่นในภาวะที่ราคาแรมบ้าคลั่งแบบนี้

### เลือก Quant

บน 16GB มันมีเพดานอยู่ ผมไล่ดูขนาดไฟล์จาก Unsloth

| Quant | ขนาด | ใส่ 16GB |
|---|---|---|
| UD-IQ3_XXS | 13.2 GB | ได้ เหลือที่เยอะกว่า |
| **UD-IQ3_S** | **13.7 GB** | **เลือกตัวนี้** |
| UD-Q3_K_S | 15.4 GB | เฉียดเกินไป |
| UD-Q3_K_M | 16.6 GB | ไม่ได้ |
| UD-Q4_K_M | 22.1 GB | ต้องการ 24GB |

ตรงนี้มีเรื่องที่ผมกังวลมาก คือ **Q3 มันจะโง่ลงแค่ไหน**

ข่าวดีคือ Qwen 3.6 ทนการบีบได้ดีผิดปกติ มีคนวัด KL divergence ไว้ พบว่า Q8_0 ของ 3.6 อยู่ที่ 0.069 เทียบกับ 3.5 ที่ 0.121 และแม้ลงถึง IQ1_M ยังรักษา top-1 ได้ 86.9%

**ข่าวร้ายคือ tool calling เป็นหมวดที่ตกหนักที่สุด** (KL 0.177) และเริ่มตกตั้งแต่ที่ Q8_0 แล้ว ไม่ต้องรอถึง Q3

ซึ่งบังเอิญเป็นสิ่งเดียวที่ ops agent ของผมต้องทำให้ถูก 5555

เอาล่ะ เถียงกับข้อมูลบนเน็ตมาพอแล้ว ถึงเวลาไปทดสอบจริง

## ทดสอบการ์ดจอจริงใน Cloud GPU

ก่อนจะจ่ายเงินสามหมื่น ผมไปเช่า 5060 Ti บน vast.ai มาลองก่อนครับ ชั่วโมงละไม่กี่บาท

คำถามที่ผมอยากได้คำตอบมี 3 ข้อ
1. IQ3_S มันพ่นข้อความมั่วมั้ย
2. tool calling พังมั้ย
3. ความเร็วจริงเท่าไหร่ที่ context ลึกๆ

### กับดักที่เจอระหว่างทาง

ก่อนจะได้คำตอบ เจอปัญหา 5 อย่างเรียงกันเลย 5555

**1. CUDA 13.2 พ่นข้อความมั่ว**

เครื่องเช่ามากับ CUDA 13.2 ซึ่งเป็นเวอร์ชันที่มีบั๊ก Unsloth ประกาศเตือนไว้ตรงๆ ว่าอย่าใช้รันโมเดล quantized เพราะได้ output มั่วและ **tool calling อาจพัง** โดยยืนยันภายในแล้วและมีรายงานจากผู้ใช้ 30+ คน

ที่เจ็บคือ **IQ3_S เป็น quant ที่โดนหนักที่สุด** ซึ่งเป็นตัวที่ผมจะใช้พอดี

ทางแก้: ใช้ prebuilt ของ Unsloth ที่ compile ด้วย toolkit 13.0 รันบนเครื่อง CUDA 13.2 ได้เลยเพราะ backward compatible ไม่ต้องลง CUDA ใหม่

และต้องเลือกไฟล์ให้ถูกด้วย ผมโหลด manifest มาเช็ค — 5060 Ti เป็น sm_120 ตัว `cuda13-older` รองรับแค่ sm 75–89 ใช้ไม่ได้ ต้องเอา `cuda13-newer`

**2. โหลดจาก GitHub ช้าจนไฟล์ไม่ครบ**

เจอ `tar: Unexpected EOF` เพราะไฟล์ได้มา 6.6 MB จาก 219 MB 5555

แก้ด้วย `aria2c -x16 -s16` แล้วเช็ค sha256 ก่อนแตกทุกครั้ง

**3. `libcublas.so.13 => not found`**

เครื่องมี library อยู่ แต่ซ่อนใน venv ของ Python ต้องไปหาแล้วเติมเข้า `LD_LIBRARY_PATH`

**4. compute buffer บวมจน OOM**

ตอนแรกผมตั้ง `-b 2048 -ub 2048` เพื่อเร่ง prefill ผลคือ

```
allocating 1972.00 MiB: cudaMalloc failed: out of memory
Segmentation fault
```

น้ำหนักโมเดล 12,634 MiB + KV 1,470 + recurrent 62 = ~14,167 จาก VRAM ที่ใช้ได้จริง 15,841 MiB เหลือ ~1,674 แต่ compute buffer ขอ 1,972

ลด `-ub` เหลือ 512 แล้วบีบ V cache เป็น q8_0 ด้วย compute buffer ตกเหลือ **493 MiB** จบเลย

**5. thinking เปิดเป็น default**

อันนี้งงที่สุดครับ ยิง request ไปแล้ว `content` ว่างเปล่า ทั้งที่ HTTP 200 และวิ่ง 97 tok/s

ปรากฏว่า token ทั้ง 150 ไปอยู่ใน `reasoning_content` หมด คือมันคิดจนหมด budget แล้วไม่เหลือให้ตอบ

แก้ด้วย `--chat-template-kwargs '{"enable_thinking":false}'`

**ตรงนี้มีกับดักซ้อนอีกชั้น** — ห้ามมีเว้นวรรคหลัง colon ถ้าเขียน `{"enable_thinking": false}` Qwen 3.6 จะปฏิเสธแบบเงียบๆ ไม่ error แต่ไม่ทำงาน

แล้วก็อีกอันคือ `-np 1` ไม่งั้น llama.cpp ตั้ง `n_parallel = 4` อัตโนมัติ แล้ว context ที่ตั้งไว้จะถูกหารสี่

### ผลที่ได้

พอผ่านกับดักทั้งหมดแล้ว คำสั่งที่ใช้จริงคือ

```bash
llama-server -m Qwen3.6-35B-A3B-UD-IQ3_S.gguf \
  -ngl 99 -c 131072 -fa on -np 1 \
  --cache-type-k q8_0 --cache-type-v q8_0 \
  --jinja --no-mmap \
  --chat-template-kwargs '{"enable_thinking":false}' \
  --ctx-checkpoints 64 --cache-ram 16384 \
  -b 2048 -ub 512 \
  --host 127.0.0.1 --port 8090
```

**หน่วยความจำ**

| | ขนาด |
|---|---|
| น้ำหนักโมเดล (41/41 layers บน GPU) | 12,634 MiB |
| KV cache @ 98,304 (q8_0 ทั้ง K และ V) | ~990 MiB |
| recurrent state | 62 MiB |
| compute buffer | 493 MiB |
| **รวมจาก nvidia-smi @ 131K** | **15,001 MiB** |

**ความเร็ว**

| context | decode |
|---|---|
| สั้น | 93 tok/s |
| 26K | 80 |
| 43K | 73 |
| 47K | 71 |
| 82K | **60** |

ตกราว 8 tok/s ต่อทุก 16K ค่อนข้างเป็นเส้นตรง ส่วน prefill อยู่ที่ 1,200–1,717 tok/s ตลอด ไม่ตกตาม context

**tool calling — 10/10** ครับ

ยิง 10 รอบด้วย schema สอง tool ผลออกมาเหมือนกันเป๊ะทุกรอบ

```
OK run_command {"cmd":"du -sh /var/log"}
```

คำถามที่ค้างมาตั้งแต่ต้นได้คำตอบแล้ว **IQ3_S ไม่ทำให้ tool calling พัง** อย่างน้อยกับ schema แบบง่ายและ single-call

### แต่ตัวเลขที่สำคัญที่สุดคืออันนี้

ผมกังวลมาตลอดว่า agentic loop จะพังเพราะต้อง re-prefill ทุก turn ที่ context ลึก

ลองยิง prompt 82K แล้วยิงซ้ำอันเดิม

| รอบ | prompt eval | เวลารวม |
|---|---|---|
| แรก | 48,051 ms / 82,527 tokens | **50.6 วินาที** |
| สอง | **45 ms / 4 tokens** | **2.5 วินาที** |

**เร็วขึ้น 20 เท่า**

llama.cpp สร้าง context checkpoint ทุก 8,192 tokens แล้ว restore ได้ พอ prompt ขึ้นต้นเหมือนเดิม มัน restore จาก checkpoint แล้ว prefill ใหม่แค่ 4 token

จ่าย 48 วินาทีครั้งเดียวตอนโหลด context เข้าไป หลังจากนั้นไม่ต้องจ่ายอีก

ถึงตรงนี้ผมมั่นใจพอที่จะจ่ายเงินแล้วครับ

## ทดสอบกับสภาพแวดล้อมจริง

benchmark มันบอกได้แค่ว่า model วิ่งเร็วแค่ไหน แต่ไม่ได้บอกว่า**ใช้ทำงานจริงได้มั้ย**

ผมเลยต้องเอามาต่อกับ Claude Code แล้วสั่งงานจริง

### หา baseline ก่อน

ก่อนอื่นผมเอา `qwen/qwen3.5-9b` บน OpenRouter มาต่อกับ Claude Code แล้วสั่งงาน: อ่านโปรเจกต์ Go ตัวหนึ่งแล้วเขียน `PROJECT_SUMMARY.md`

ผลจาก session log

| | ค่า |
|---|---|
| tool call ทั้งหมด | 18 (Read 10, Bash 7, Write 1) |
| tool call error | 2 |
| `[Your previous response had no visible output]` | 3 |
| เวลา | 2 นาที 10 วินาที |
| input / output tokens | 1,456,711 / 12,943 |
| context สูงสุดต่อ request | **86,638** |
| ค่าใช้จ่าย | ~$0.15 |

error สองครั้งเป็นการเดาชื่อไฟล์ (`package.json` ใน repo Go, `CLAUDE.md` ที่ไม่มี) ส่วน "no visible output" คือโมเดลยิง tool call ออกมาโดยไม่มีข้อความประกอบ จน harness ต้องกระทุ้ง

**เลข 86,638 คือตัวที่กำหนดทุกอย่างต่อจากนี้** งาน agentic จริงต้องการ context ระดับแสน ไม่ใช่หลักหมื่น

### ต่อ Claude Code เข้ากับ Local Model

ตรงนี้ผมลองสองทาง

**ทางแรก: ตั้ง env ของ Claude Code ตรงๆ**

```json
{
  "env": {
    "ANTHROPIC_BASE_URL": "http://localhost:10000",
    "ANTHROPIC_AUTH_TOKEN": "local",
    "ANTHROPIC_DEFAULT_OPUS_MODEL": "...",
    "ANTHROPIC_DEFAULT_SONNET_MODEL": "...",
    "ANTHROPIC_DEFAULT_HAIKU_MODEL": "..."
  }
}
```

ต้อง pin ทั้ง 4 ตัว เพราะ Claude Code ขอโมเดลคนละ tier ตามประเภทงาน ถ้าตั้งแค่ `ANTHROPIC_MODEL` ช่อง Haiku จะยังขอโมเดลจริงแล้วพัง

**ทางที่สอง: Claude Code Router (CCR)**

ทางนี้ดีกว่าเพราะรับหลาย provider พร้อมกันได้ แยก routing ตามประเภทงานได้ด้วย — งานหนักไป Opus งาน volume สูงไป local

**แต่ตรงนี้เจอกับดักที่ผมอยากเตือนไว้เลย**

พอตั้ง CCR เสร็จ **Claude Code ปกติของผมพังไปด้วย** ขึ้น error แบบนี้

```
Failed to read identity token file at
.../ccr-claude-code-wif-token-default-claude-code
```

ผมไปแกะซอร์สของ CCR v3.0.21 ดู เจอว่า

```js
function AA(e, t) {
  return V8(t.scope)
    ? path.join(profileDir, "claude", "settings.json")   // แยก
    : expandHome(t.settingsFile || "~/.claude/settings.json")  // ทับของจริง
}
function V8(e) { return e === "ccr" || e === "custom" }
```

แปลว่า **มีแค่ scope `ccr` กับ `custom` เท่านั้นที่แยกไฟล์** ส่วน scope `global` เขียนลง `~/.claude/settings.json` ของเราตรงๆ

**และค่าเริ่มต้นคือ `global`** ครับ 5555

ข่าวดีคือมันสำรองไฟล์เดิมไว้ให้ที่ `~/.claude/settings.json.ccr-original` กู้กลับได้

**ใครจะใช้ CCR อย่าลืมตั้ง scope เป็น `ccr` ตอนสร้าง profile นะครับ**

### ผลจากงานจริง

พอต่อได้แล้วยิงงานจริง ตัวเลขจาก log

| | turn A | turn B | turn C |
|---|---|---|---|
| context | 26,353 | 37,038 | 47,234 |
| prefill | 837 tokens @ 1,508 t/s | 6,572 @ 1,597 t/s | 584 @ 1,228 t/s |
| decode | 7 tokens @ 90.4 t/s | 137 @ 75.6 t/s | 197 @ 71.2 t/s |
| **เวลาต่อ turn** | **0.63 วิ** | **5.93 วิ** | **3.24 วิ** |

turn ที่พ่นแค่ 7 token คือ tool call ล้วน ส่วนที่พ่นร้อยกว่า token คือข้อความ

**สภาพที่ควรเป็นคือคอขวดย้ายไปอยู่ที่ decode** — turn หนึ่งวัดได้ prefill 275 ms / decode 6,450 ms คือ 96% ของเวลาคือรออ่านคำตอบ

ซึ่งแก้ไม่ได้และไม่ต้องแก้ครับ เพราะ 71–80 tok/s อยู่เหนือ Opus 5 (57) และอยู่ในย่านเดียวกับ Sonnet 5 (66–78) อยู่แล้ว

### สิ่งที่เจอเพิ่มตอนใช้จริง

**checkpoint invalidation เกิดจริง**

```
Checking checkpoint with [25938] against 25844...   ← ไม่ผ่าน
Checking checkpoint with [25515] against 25844...   ← ผ่าน
erased invalidated context checkpoint
```

Claude Code แก้ context ย้อนหลัง (compaction หรือแทนที่ tool result) checkpoint ที่ใกล้ที่สุดเลยใช้ไม่ได้ ต้องถอยไปตัวก่อนหน้า

เคสนี้เสีย prefill 401 token = 275 ms ไม่เจ็บ แต่ถ้าถอยไม่เจอเลยจะต้อง prefill ทั้ง 25K ซึ่งราว 17 วินาที

**checkpoint ชนเพดาน**

```
created context checkpoint 32 of 32
erasing old context checkpoint (pos_min = 28384)
```

ค่า default 32 จุดเต็มแล้วต้องทิ้งของเก่า แก้ด้วย `--ctx-checkpoints 64`

**prompt cache โตเร็ว**

```
cache state: 8 prompts, 4564.559 MiB (limits: 8192.000 MiB)
```

prompt 82K จากตอนทดสอบเมื่อวานยังนอนกินไป 1,676 MiB ทั้งที่ session จบไปแล้ว พอแตะ 8 GB จะเริ่ม evict แบบสุ่ม แก้ด้วย `--cache-ram 16384` แล้ว restart

เอาล่ะ ทดสอบมาถึงตรงนี้ ผมมั่นใจแล้วว่าซื้อได้ ไปซื้อของกัน

## ซื้อการ์ดจอ และประกอบคอม Homelab

หัวข้อนี้ผมอยากเขียนไว้เตือนใจตัวเอง เพราะกว่าจะได้ใช้งานจริง เสียเวลาไปหลายวันกับเรื่องที่ไม่เกี่ยวกับ AI เลยแม้แต่นิดเดียว 5555

### แผนเดิมคือเปลี่ยนแค่การ์ดจอ

ตอนนั้นเครื่องผมเป็นแบบนี้

- CPU: AMD Ryzen 5 3500 (6 core ไม่มี SMT)
- GPU: AMD RX 6600
- Mainboard: ASRock A520M/ac
- RAM: 16x2 = 32GB
- PSU: SilverStone SST-ET700-MG 700W Gold อายุ 5 ปี

แผนคือเปลี่ยนแค่การ์ดจอเป็น MSI RTX 5060 Ti 16G VENTUS 2X OC PLUS แล้วจบ

ผมเช็คแล้วว่า PSU 700W เกินพอ (โหลดจริงราว 320W) และการ์ดยาว 227 มม. ใส่เคส mATX ได้สบาย

**แล้วก็เจอนรกครับ**

### อาการที่เจอ

เสียบการ์ดเสร็จ เปิดเครื่อง พัดลมหมุนแป๊บเดียวแล้วดับ

ถอดการ์ดออก เปิดได้ปกติ

ใส่กลับ ลองใหม่ คราวนี้ติด แต่พอเสียบสาย HDMI **เครื่องดับทันที**

เปลี่ยนไปใช้ DisplayPort ผ่านหัวแปลง ใช้ได้ แต่พอเข้า Windows ไปสักพักก็ดับเอง

### ไล่หาสาเหตุ

ผมกับ AI ไล่กันอยู่หลายวัน สมมติฐานที่ตั้งขึ้นมาแล้วตกไปทีละอัน

**สมมติฐานที่ 1: PSU รับ transient spike ไม่ไหว**

ทฤษฎีนี้ฟังดูเข้าท่ามาก การ์ดยุคใหม่กระชากไฟเป็นช่วงสั้นๆ ระดับมิลลิวินาที สูงกว่าค่าเฉลี่ยหลายเท่า PSU เก่าที่ capacitor เสื่อมจะตอบสนองไม่ทันแล้วสั่ง OCP ตัด

Igor's Lab วัดด้วยออสซิลโลสโคปยืนยันว่ากลไกนี้มีจริง และ Seasonic ก็ระบุ "An aging PSU" เป็นสาเหตุหนึ่งโดยตรง

แต่พอเอาไปทดสอบที่ร้าน ปรากฏว่า **Corsair VS550 อายุ 5 ปีเท่ากัน 550W 80+ White (เกรดต่ำกว่า) รันการ์ดผมได้สบาย**

ทฤษฎีตกครับ ถ้าเป็นเรื่อง transient จริง VS550 ก็ควรพังด้วย

**สมมติฐานที่ 2: BIOS เก่าเกินไป**

A520M/ac ออกปี 2020 การ์ดออกปี 2025 ห่างกัน 5 ปี และ ASRock เคยออก BIOS 2.30 ที่ระบุว่า "Improve GPU compatibility for GeForce RTX 40 series" แสดงว่าเรื่องนี้เกิดขึ้นได้จริง

ผมอัป BIOS เป็น 4.10 (ตัวล่าสุด ออก 20 ส.ค. 2026)

**ยังดับเหมือนเดิม**

และที่แย่กว่านั้นคือ **RX 6600 ที่เคยใช้ได้ ตอนนี้ก็ดับด้วย** 5555

**สมมติฐานที่ 3: UPS**

ผมเสียบผ่าน UPS อยู่ ซึ่งอาจกำลังไม่พอหรือแบตเสื่อม

ทดสอบด้วยการเสียบปลั๊กผนังตรงๆ — **ยังดับ** ตกไปอีกข้อ

### สาเหตุจริง

สุดท้ายเจอตอนขยับสายไฟเล่นๆ ครับ

**พอขยับสาย EPS ฝั่ง PSU แล้วเครื่องติดเอง**

นั่นคือหลักฐานตรงๆ ว่าหน้าสัมผัสมีปัญหา ไม่ใช่เรื่องกำลังไฟ ไม่ใช่ transient ไม่ใช่การ์ด ไม่ใช่เมนบอร์ด

**PSU มันเจ๊งครับ** จบ

แล้วมันอธิบายทุกอย่างได้หมด — ทำไมดับแบบสุ่ม ทำไมบางทีติดบางทีไม่ติด ทำไมเปลี่ยนการ์ดแล้วอาการเปลี่ยน (เพราะทุกครั้งที่ถอดเข้าถอดออก สายมันขยับ)

### บทเรียน

ผมเสียเวลาไปหลายวันเพราะไล่จากสมมติฐานที่ซับซ้อนก่อน แทนที่จะเช็คของพื้นฐานให้ครบ

ถ้าย้อนกลับไปได้ ผมจะทำแบบนี้
1. เช็คสายทุกเส้น ขยับดู เปลี่ยนเส้น
2. เอาไปให้ร้านสลับ **แค่ PSU** โดยใช้บอร์ดกับ CPU ของเรา
3. ค่อยไปคิดเรื่องทฤษฎี

ข้อ 2 สำคัญมาก เพราะที่ร้านทดสอบให้ผมนั้นเขาเปลี่ยนทั้ง PSU และเมนบอร์ดพร้อมกัน (ใช้เครื่องทดสอบของร้าน) ซึ่งพิสูจน์ได้แค่ว่า **การ์ดไม่เสีย** เท่านั้น แยก PSU กับเมนบอร์ดออกจากกันไม่ได้

### สรุปว่าซื้ออะไรบ้าง

- **Corsair RM850e** 3,590 บาท (ATX 3.1, ประกัน 7 ปี, fully modular, สาย CPU 2 เส้น)
- **ASUS PRIME B550M-A** — ได้ PCIe 4.0 แทน 3.0 ซึ่งสำคัญเพราะ 5060 Ti เดินแค่ x8 บน Gen3 x8 ได้ 7.9 GB/s ส่วน Gen4 x8 ได้ 15.8 GB/s เท่ากับ Gen3 x16
- **CPU ใหม่** (AM4 เหมือนเดิม)

จากแผน "เปลี่ยนแค่การ์ดจอ" กลายเป็นเปลี่ยนครึ่งเครื่อง 5555

## ติดตั้ง AI Server สำหรับ LLM และ ComfyUI

มาถึงส่วนที่สนุกแล้วครับ

### เลือก OS

ผมเลือก **dual boot** — Ubuntu Server สำหรับ LLM/ComfyUI, Windows สำหรับเกม

เหตุผลที่เลือก Ubuntu เป็นหลัก
- **ไม่มี silent VRAM fallback** — Windows พอ VRAM ไม่พอ ไดรเวอร์จะแอบเอาแรมมาหนุนแล้วช้าลงมากโดยไม่บอก ส่วน Linux จะ error ตรงๆ
- **VRAM ว่างมากกว่า** เพราะ headless ไม่มี desktop กิน — เครื่องผม idle ที่ 18 MiB เทียบกับเครื่องเช่าที่ 128 MiB
- คำสั่งตรงกับที่ทดสอบมาทั้งหมด ไม่ต้องแปลง

**ข้อควรรู้: ลง Windows ก่อน แล้วค่อยลง Ubuntu** เพราะ Windows ไม่ตรวจหา OS อื่นและจะเขียนทับ boot sequence ส่วน Ubuntu จะตรวจเจอ Windows แล้วสร้างเมนู GRUB ให้เอง

### ตอนติดตั้ง Ubuntu เจอจอดำ

เสียบ USB บูตแล้ว installer ไม่ขึ้น

สาเหตุคือ **nouveau** (ไดรเวอร์โอเพนซอร์สใน installer) ยังไม่รองรับ Blackwell พอมันพยายามตั้งค่าการ์ดที่ไม่รู้จัก ก็จอดำ

แก้ด้วยการกด `e` ที่เมนู GRUB แล้วเติม `nomodeset` ต่อท้ายบรรทัด `linux`

`nomodeset` คือบอก kernel ว่าอย่าเพิ่งเข้าควบคุมการ์ดจอ ใช้โหมดพื้นฐาน (VESA/EFI framebuffer) แทน ได้ภาพความละเอียดต่ำ ไม่มี acceleration แต่**เห็นภาพ** ซึ่งพอสำหรับติดตั้ง

**หลังลงไดรเวอร์จริงแล้วอย่าลืมเอาออก** ไม่งั้นจะเสียประสิทธิภาพและกระทบ CUDA

### ลงไดรเวอร์

```bash
sudo ubuntu-drivers devices
sudo apt install -y nvidia-driver-595-open
sudo reboot
nvidia-smi
```

ได้ผลตามนี้

```
NVIDIA-SMI 595.84    Driver Version: 595.84    CUDA Version: 13.2
NVIDIA GeForce RTX 5060 Ti    18MiB / 16311MiB    36C
```

**CUDA 13.2 อีกแล้ว** 5555 เหมือนเครื่องเช่าเป๊ะ ก็ใช้ prebuilt CUDA 13.0 เหมือนเดิม

### CUDA runtime หาย

ไดรเวอร์จาก `ubuntu-drivers` ให้แค่ driver **ไม่ได้ให้ CUDA runtime**

```bash
ldd ~/llm/llama/libggml-cuda.so | grep -i "not found"
libcudart.so.13 => not found
libcublas.so.13 => not found
```

แก้ด้วยการเพิ่ม repo ของ NVIDIA แล้วลง runtime **เวอร์ชัน 13.1** (ไม่ใช่ 13.2 ที่มีบั๊ก และไม่ใช่ 13.3 ที่ยังไม่มีใครยืนยัน)

```bash
wget https://developer.download.nvidia.com/compute/cuda/repos/ubuntu2404/x86_64/cuda-keyring_1.1-1_all.deb
sudo dpkg -i cuda-keyring_1.1-1_all.deb
sudo apt update
sudo apt install -y libcublas-13-1 cuda-cudart-13-1
```

แล้วลงทะเบียนกับ ldconfig ไปเลย จะได้ไม่ต้องมาตั้ง `LD_LIBRARY_PATH` ทุกที่

```bash
echo "/usr/local/cuda-13.1/targets/x86_64-linux/lib" | sudo tee /etc/ld.so.conf.d/cuda-13.1.conf
sudo ldconfig
```

### จัดโครงสร้างไฟล์

```
~/llm/
  llama/                      binaries
  models/
    qwen36-35b/
      Qwen3.6-35B-A3B-UD-IQ3_S.gguf
      run.sh
  app/
    ComfyUI/                  repo ของ comfy — ไม่แตะ
    comfy/
      run.sh                  launcher ของเรา แยกออกมา
  systemd/
    llama@.service
    comfyui.service

/data/                        HDD 900 GiB ext4
  comfy/
    models/
    outputs/
```

ผมแยก `run.sh` ของ ComfyUI ออกมาไว้ที่ `app/comfy/` ไม่ปนกับ repo เวลา `git pull` จะได้ไม่มีไฟล์แปลกปลอม

ส่วน `~/llm/systemd/` เก็บ unit file ต้นฉบับไว้ แก้ที่นี่แล้วค่อย copy ไป `/etc/systemd/system/` จะได้เอาขึ้น git ได้

### systemd แบบ template

ตรงนี้ผมชอบมาก ใช้ **template unit** ตัวเดียวรองรับได้ทุกโมเดล

```ini
[Unit]
Description=llama.cpp server (%i)
After=network-online.target tailscaled.service
Wants=network-online.target
Conflicts=comfyui.service

[Service]
Type=simple
User=thw-home-gpu
WorkingDirectory=/home/thw-home-gpu/llm
Environment=LD_LIBRARY_PATH=/home/thw-home-gpu/llm/llama
ExecStart=/home/thw-home-gpu/llm/models/%i/run.sh
Restart=on-failure
RestartSec=5
KillSignal=SIGINT
TimeoutStopSec=60

[Install]
WantedBy=multi-user.target
```

`%i` จะถูกแทนด้วยชื่อหลัง `@` ตอนรัน

```bash
sudo systemctl start llama@qwen36-35b
```

→ รัน `/home/thw-home-gpu/llm/models/qwen36-35b/run.sh`

พอจะเพิ่มโมเดลใหม่ก็แค่สร้างโฟลเดอร์กับ `run.sh` **ไม่ต้องแตะ systemd เลย**

### ตัวที่ผมชอบที่สุด: `Conflicts=`

ปัญหาคือ LLM กิน VRAM ไป 14.8 GB จาก 16 GB รันพร้อม ComfyUI ไม่ได้

ตอนแรกผมคิดจะเขียนสคริปต์ `pkill` เอา แต่ปรากฏว่า systemd มีให้อยู่แล้ว

```ini
Conflicts=comfyui.service
```

บรรทัดเดียวครับ **ทำงานสองทาง** สตาร์ท ComfyUI จะหยุด llama ให้ และกลับกัน

```bash
comfy-start      # llama หยุดเอง
llm-start        # comfyui หยุดเอง
gpu-free         # หยุดทั้งคู่ ก่อนเล่นเกม
```

### ลง ComfyUI

```bash
cd ~/llm/app
git clone https://github.com/comfyanonymous/ComfyUI
cd ComfyUI
uv venv --python 3.12
source .venv/bin/activate
uv pip install torch torchvision torchaudio --index-url https://download.pytorch.org/whl/cu130
uv pip install -r requirements.txt
```

**ใช้ Python 3.12 ไม่ใช่ 3.14** เพราะ custom node หลายตัวยังตามไม่ทัน

แล้วย้าย models กับ outputs ไป HDD เพราะมันบวมเร็วมาก

```bash
mkdir -p /data/comfy/{models,outputs}
cd ~/llm/app/ComfyUI
mv models/* /data/comfy/models/
mv output/* /data/comfy/outputs/
rmdir models output
ln -s /data/comfy/models  models
ln -s /data/comfy/outputs output
```

**กับดักสุดท้ายที่เจอ** — ลง custom node แล้วขึ้น

```
error: externally-managed-environment
```

ทั้งที่ activate venv แล้ว

สาเหตุคือ **`uv venv` ไม่ลง `pip` ให้ใน venv** (uv ใช้ `uv pip` แทน) พอ script ของ custom node เรียก `pip` ตรงๆ มันเลยหลุดไปเจอตัวของระบบ

```bash
which python   # → .venv/bin/python  ถูก
which pip      # → /usr/bin/pip      ผิด!
```

แก้ง่ายมาก

```bash
uv pip install pip
hash -r
```

ต้องมี `pip` จริงใน venv ไว้ให้เครื่องมืออื่นเรียก ส่วนเราใช้ `uv pip` ต่อไปได้ปกติ

## สรุป

### ตัวเลขสุดท้าย

**Qwen3.6-35B-A3B UD-IQ3_S บน RTX 5060 Ti 16GB** — llama.cpp b8811 (CUDA 13.0 build), context 131,072

| | เครื่องเช่า (vast.ai) | **เครื่องผม** |
|---|---|---|
| VRAM idle | 15,001 MiB | **14,836 MiB** |
| VRAM @ 82K | 15,001 | **14,998** |
| decode @ ctx สั้น | 93.2 t/s | **91.9 t/s** |
| decode @ 82.5K | 59.8 | **58.9** |
| prefill @ 82.5K | 1,717 t/s | **1,688** |
| turn ซ้ำ (checkpoint hit) | 2.50 วิ | **2.57 วิ** |
| tool call | 10/10 | **10/10** |

ทุกช่องต่างกันไม่เกิน 2% ครับ

ผมคิดว่าตรงนี้แหละคือส่วนที่มีค่าที่สุดของทั้งบทความ เพราะ receipt ที่เจอบนเน็ตส่วนใหญ่มาจากเครื่องเดียว ไม่มีใครยืนยันซ้ำ — ของผมทดสอบบนสองเครื่องที่ต่างกันคนละแบบ (container บน cloud กับ bare metal ที่บ้าน) แล้วได้ผลตรงกัน

### กลับมาที่โจทย์ตอนต้น

ผมตั้งไว้ว่าต้องได้ไม่ต่ำกว่า **50 tok/s**

ผลจริงคือ 92 tok/s ที่ context สั้น และ 59 tok/s ที่ 82K — **ผ่านทั้งสองกรณี**

เทียบกับ Cloud Model ที่ผมใช้อยู่ (จาก Artificial Analysis)

| Model | tok/s |
|---|---|
| Haiku 4.5 | 92 |
| Sonnet 5 | 66–78 |
| **ตัวนี้ @ 26–47K** | **71–80** |
| Opus 5 | 57 |

อยู่ในย่านเดียวกับ Sonnet และเร็วกว่า Opus ครับ

ซึ่งจริงๆ แล้วนี่คือเรื่องที่ทำให้ผมประหลาดใจที่สุดในการทดลองทั้งหมด — ผมคิดมาตลอดว่า local model จะช้ากว่า cloud มาก แต่พอวัดจริงแล้วความเร็วพ่น token มันใกล้เคียงกัน

ความต่างจริงอยู่ที่ **ความฉลาด** ไม่ใช่ความเร็ว ซึ่งก็เป็นเหตุผลที่ผมออกแบบให้ local เป็นลูกน้องของ Opus ตั้งแต่แรก

### สิ่งที่ยังไม่ได้พิสูจน์

ผมอยากพูดตรงๆ ว่ามีอะไรที่ยังตอบไม่ได้

**tool calling ที่ 10/10 ครอบคลุมแค่ single-call กับ schema ง่ายๆ** ส่วน multi-turn agent loop ที่มี tool เยอะกว่านี้ยังต้องวัดต่อ และงานวิจัยเรื่อง KL divergence ก็บอกว่า tool calling คือหมวดที่ quant กระทบหนักที่สุด

**MTP ยังใช้ไม่ได้** บน build นี้ log ขึ้นว่า `speculative decoding not supported by this context` ทั้งที่ควรเร่งได้ 1.4–2.2 เท่า

**TurboQuant ยังไม่ได้ลอง** มีคนรายงานว่ารัน Q4_K_M ที่ context 262,144 บน RTX 5080 16GB ได้ 70 tok/s ด้วย `-ctk turbo3 -ctv turbo3` ถ้าอันนี้ทำงานบน 5060 Ti ด้วย ปัญหา Q3 ที่ค้างอยู่ก็หายไปเลย

### แล้วมันคุ้มมั้ย

ถ้าถามว่าคุ้มในแง่เงิน — **ไม่ครับ** 5555

ผมจ่ายไปประมาณ 40,000 (การ์ด + PSU + เมนบอร์ด + CPU) เทียบกับค่า API ที่ session ละ $0.15 ต้องรัน 20 session ต่อวันติดกัน 10 เดือนถึงจะคืนทุน แล้วยังไม่นับค่าไฟกับเวลาที่เสียไปกับการไล่หาสาเหตุเครื่องดับอีก 5555

แต่ถ้ากลับไปที่เหตุผลตอนต้นบทความ — **Privacy** กับ **อิสระในการใช้งาน** — อันนี้ตีเป็นเงินไม่ได้

เครื่อง Prod ของผมมี secret และ sensitive data ที่ผมไม่อยากให้ Cloud Model เห็น การมี local model ที่ทำงาน ops ได้เร็วพอและเรียก tool ได้ถูก แล้วส่งงานคิดหนักไปให้ Opus เฉพาะเรื่องที่ไม่มีข้อมูลอ่อนไหว — นี่คือสิ่งที่ผมต้องการตั้งแต่แรก

และตอนนี้มันทำงานได้จริงแล้วครับ

---

*ตัวเลขทั้งหมดในบทความนี้วัดเองบนเครื่องจริง ส่วนที่อ้างอิงจากแหล่งอื่นระบุที่มาไว้แล้ว ใครรัน 5060 Ti อยู่แล้วได้ตัวเลขต่างจากนี้มาแลกกันได้ครับ*

### แหล่งอ้างอิง

**ผลวัดบน RTX 5060 Ti**
- club-5060ti — https://github.com/5p00kyy/club-5060ti
- njannasch (รันกับ OpenCode จริง) — https://njannasch.dev/blog/running-qwen-3-5-35b-a3b-on-5060-ti/
- LLMKube (dual 5060 Ti + คำอธิบาย DeltaNet) — https://llmkube.com/blog/hybrid-moe-offloading-qwen-36-deltanet

**เรื่อง MoE offload**
- llama.cpp PR #15952 — https://github.com/ggml-org/llama.cpp/pull/15952
- llama.cpp PR #18934 — https://github.com/ggml-org/llama.cpp/pull/18934
- dzx.fr — https://dzx.fr/blog/local-ai-coding/

**บั๊ก CUDA 13.2**
- Unsloth Issue #4849 — https://github.com/unslothai/unsloth/issues/4849
- prebuilt ที่ใช้ — https://github.com/unslothai/llama.cpp/releases/tag/b8811

**Model**
- Qwen3.6-35B-A3B — https://huggingface.co/Qwen/Qwen3.6-35B-A3B
- GGUF — https://huggingface.co/unsloth/Qwen3.6-35B-A3B-GGUF
- คู่มือ Unsloth — https://unsloth.ai/docs/models/qwen3.6

**อื่นๆ**
- ความเร็ว Claude — https://artificialanalysis.ai/providers/anthropic
- Igor's Lab เรื่อง transient spike — https://www.igorslab.de/en/when-the-power-supply-suddenly-shuts-off-load-peaks-from-graphics-card-and-cpu-measured-and-evaluated-together-basics-practice/
