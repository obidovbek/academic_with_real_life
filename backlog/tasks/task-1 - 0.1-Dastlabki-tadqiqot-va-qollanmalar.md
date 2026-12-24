---
id: TASK-1
title: 0.1 Dastlabki tadqiqot va qo'llanmalar
status: In Progress
assignee:
  - '@claude'
created_date: '2026-12-24T13:09:00Z'
updated_date: '2026-12-24T22:40:03Z'
field_updated_at:
  content: '2026-12-24T22:40:03.922Z'
labels: []
milestone: m-0
dependencies: []
priority: high
ordinal: 1000
workflow_history:
  - at: '2026-12-24T22:40:03Z'
    checked: {ac: [3]}
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
So'rov (2026-12-24): Xitoy ilmni hayotga qanday tatbiq etayotgani hamda Xitoy va Germaniya akademik hayotni sanoat bilan qanday uyg'unlashtirayotgani haqida hammasini o'rganish va buni O'zbekistonda qilish uchun reja tuzish.

Natija: research/ papkasida manbali dosyelar (inglizcha), backlog/docs da o'zbekcha qo'llanmalar, doskada bosqichlar va keyingi real vazifalar.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 @claude backlog-starter'ni o'rnatish va loyiha tavsifini yozish
- [x] #2 @claude 11 yo'nalish bo'yicha manbali dosyelar yozish (research/)
- [x] #3 @claude Dosyelardagi fakt va raqamlarni mustaqil qayta tekshirish
- [ ] #4 @claude O'zbekiston uchun strategiya va shaxsiy yo'l xaritasini ishlab chiqish
- [ ] #5 @claude 9 ta o'zbekcha qo'llanmani yozish (backlog/docs)
- [ ] #6 @claude Bosqichlar va keyingi vazifalarni doskaga yozish
<!-- AC:END -->

## Definition of Done
<!-- DOD:BEGIN -->
- [ ] #1 Result checked (facts have sources)
- [ ] #2 Task summary written
<!-- DOD:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
Qolgan qadamlar rejasi (2026-12-24 holatiga; yangi sessiya shu yerdan davom etadi)

Holat: research/ da 11 ta inglizcha dosye bor (taxminan 75 500 so'z, 956 manba). Hammasida sarlavha ostidagi status qatorida "draft, not yet independently verified" turibdi. backlog/docs da doc-1 ... doc-9 ochilgan, ichi bo'sh.

#3 Dosyelarni mustaqil qayta tekshirish
- Usul: har bir dosyeni uni yozmagan alohida tekshiruvchi (subagent) o'qiydi, eng muhim 20-25 da'voni (raqam, sana, nom, qoida) tanlaydi va har birini ko'rsatilgan manbadan yoki mustaqil manbadan tekshiradi. Ko'p agentli workflow faqat Bekzod ruxsat bergan bo'lsa ishlatiladi.
- Xato dosyening o'zida tuzatiladi; tasdiqlanmagani [unverified] deb belgilanadi yoki olib tashlanadi; fayl oxiriga "Verification log" bo'limi qo'shiladi (nima tekshirildi, hukm, manba); sarlavha ostidagi status qatori "verified <sana>" ga o'zgartiriladi.
- (S) belgili manbalarga alohida e'tibor: sahifa ochilmagan, faqat qidiruv natijasidan olingan. 04-dosyeda 110 tadan 55 tasi, 07-dosyeda 91 tadan 28 tasi, 11-dosyeda 124 tadan 100 ga yaqini shunday.
- Tadqiqotchilar o'zi shubhali deb ko'rsatgan joylar:
  01: universitet patentlarini sanoatga joriy etish ulushi (3,9% dan 10,1% ga) - o'lchash usuli noma'lum; 2025-yilgi texnologiya shartnomalari hajmi.
  02: Xefey shahrining CXMT'dagi ulushi qiymati (33% va 1,1 trln yuan bir-biriga mos emas); yangi turdagi institutlar soni (oxirgi rasmiy son 2021-yil); XbotPark raqamlari.
  03: muhandislik magistr-doktorantlari islohotidagi raqamlar (deyarli 26 000 talaba, 50 ta kollej); Toshkentdagi Luban ustaxonasi sanalari.
  04: "ilmiy hovli" (Science and Technology Backyard) natijalari faqat dastur asoschilari maqolalaridan; O'zbekistonda suv tejash qamrovi (rasmiy 61%, jurnalistik manbada 5%).
  05: GWK jadvalidan olingan qiymatlar (qatorlar siljigan bo'lishi mumkin); Fraunhofer formulasining hozirgi parametrlari; DATI o'rniga kelgan DAFG.
  06: 2026-yilgi yangi shogirdlik shartnomalari soni (459 500); korxonada yozilgan bitiruv ishlari ulushi topilmagan.
  07: JITRI Fraunhoferdan andoza olgani tasdiqlanmagan; ayrim davlatlar raqamlari faqat qidiruv parchasidan.
  08: tadqiqot xarajatining YaIMdagi ulushi (hisobda 0,08-0,09%, rasmiy baza 0,16%); PF-58, PF-213, PQ-380, UP-54, UP-98, PF-209, PF-242 raqam va sanalari; 2027-yil 1-yanvardan kuchga kiradigan qoidalar.
  08 va 09: bitta farmon ikki xil yozilgan (PF-209 va UP-209; PF o'zbekcha, UP ruscha qisqartma) - bir xillashtirish kerak.
  09: MUNIS natijalari; texnoparklar soni (32 dan 27 ga); TTPU boshqaruvi va shartnoma daromadi; korxonalar universitetlarga tadqiqot uchun aslida qancha to'layotgani topilmagan.
  10: DAAD saytlari 2026-12-17 dan beri ishlamayotgani; Humboldt cheklovlari (har chaqiriqda 800 ariza, 90 kun qoidasi); top-300 PhD darajasining to'g'ridan-to'g'ri tan olinishi; barcha muddatlar.
  11: bibliografik yozuvlarning aniqligi; ilmiy tadqiqotga pul sarflaydigan firmalar ulushi (2019: 34,8%, 2024: 4,0%).
- Oxirida bitta "to'liqlik tanqidchisi" hamma dosyeni o'qib, yetishmayotgan mavzularni sanaydi; muhimlari bo'yicha qo'shimcha qidiruv qilinadi.

#4 Strategiya va shaxsiy yo'l xaritasi
- Uchta mustaqil taklif, har biri boshqa burchakdan: (a) institut quruvchi - Fraunhofer va JITRI qoidasini (davlat puli buyurtmachi daromadiga bog'lanadi) mavjud laboratoriyalarga qo'llash; (b) pastdan pilot - bitta kafedra, bitta korxona yoki bitta soha (TTPU - PoliTo - Uzavtosanoat - BYD yo'lagi, amaliy doktorantura, qishloq uchun "ilmiy hovli"); (c) shubhachi - nima ishlamaydi, eng arzon birinchi qadam, shaxsiy martaba xavfi.
- To'rtinchi baholovchi ularni solishtirib bitta tavsiya chiqaradi: O'zbekiston uchun ketma-ketlik va Bekzod uchun 2027-2032 yo'l xaritasi. Natija doc-6 va doc-7 ga asos bo'ladi.

#5 To'qqizta qo'llanma (backlog/docs; fayllar ochilgan, frontmatter'ga tegilmaydi)
- doc-1 Katta manzara: hamma dosyedan. doc-2 Xitoy modeli: 01-04. doc-3 Germaniya modeli: 05-06. doc-4 Taqqoslash va saboqlar: 07. doc-5 O'zbekiston bugun: 08-09. doc-6 O'zbekiston uchun strategiya: #4 natijasi. doc-7 Shaxsiy yo'l xaritasi: 10 va #4. doc-8 O'rganish dasturi: 11. doc-9 Atamalar lug'ati: hammasidan.
- Til: sodda o'zbekcha; atamaning asl shakli (xitoycha, nemischa, inglizcha) birinchi marta qavsda; har bir raqam yonida yili va qaysi dosyedan olingani; fakt va talqin ajratiladi; har biri taxminan 1 500-2 500 so'z.
- Yozilgach, har bir qo'llanma dosyelarga solishtirib mustaqil tekshiriladi.

#6 Bosqichlar va vazifalar
- Bosqichlar (milestone): 0 Poydevor (bor); keyin O'rganish (PhD davomida), Tajriba (Germaniya va Xitoyni ichkaridan ko'rish), Ko'prik (O'zbekiston bilan aloqa va birinchi pilot), Qaytish va qurish.
- Vazifa qilib faqat oldindagi 3-10 ta real ish qo'shiladi; uzoq bosqichlar uchun bir nechta Locked vazifa.
- Birinchi vazifalardan biri @bekzod uchun: PhD sohasi, o'qish yili, himoya sanasi va yoshini yozib qo'yish - stipendiyalarning muddat va yosh chegaralari shunga bog'liq (10-dosye, 8-bo'lim).
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
2026-12-24 · #1 done. Starter o'rnatildi (14 fayl), CLAUDE.md tavsifi yozildi, bajarilganlik mezoni tadqiqot ishiga moslandi, 9 ta bo'sh qo'llanma ochildi (doc-1 … doc-9).

2026-12-24 · #2: 11 ta agent parallel ravishda internetdan manba yig'ib, har biri bitta dosye yozmoqda (Xitoy ×4, Germaniya ×2, taqqoslash, O'zbekiston ×2, shaxsiy yo'l, nazariya). Natija: research/*.md.

2026-12-24 · #2 done. 11 ta dosye research/ papkasida: jami 76 800 so'z, 969 ta raqamlangan manba, 48 ta [unverified] belgisi. Tekshiruv: har bir faylda barcha bo'limlar va manbalar ro'yxati borligi skript bilan tekshirildi, agentlarning xulosa va bo'shliqlar ro'yxati o'qildi. Dosyelar hali mustaqil qayta tekshirilmagan (#3).

2026-12-24 · #2 aniqlik: oxirgi agent (nazariya) dosyesini qisqartirib yakunladi; workflow 11/11 agent bilan xatosiz yopildi. Yakuniy hajm: taxminan 75 500 so'z, 956 ta raqamlangan manba.

2026-12-24 · Sessiya shu yerda to'xtatildi: Bekzod keyinroq yangi chatdan davom ettiradi. Qolgan qadamlar qanday bajarilishi vazifaning reja (Implementation Plan) bo'limida yozilgan. Davom etish joyi: #3.

2026-12-24 · #3: cloud sessiyada davom. Har bir dosyeni alohida mustaqil tekshiruvchi (subagent) o'qiydi, 20-25 ta asosiy da'voni manbadan tekshiradi, xatoni tuzatadi, Verification log qo'shadi.

2026-12-24 · #3 qisman bajarildi, belgilanmadi. 11 ta mustaqil tekshiruvchi 357 ta asosiy da'voni tekshirdi: 249 tasdiqlandi, 32 tuzatildi, 15 tasida manbalar zid (ikkala raqam yozildi), 56 tasi tasdiqlanmadi ([unverified]), 5 tasi tekshirilmay qoldi. Har bir dosyeda Verification log bor. Cheklov: cloud sessiya tarmog'i manba sahifalarini ochishga ruxsat bermadi (faqat qidiruv ishladi), shuning uchun hamma dosye 'partially verified' deb belgilandi, 'verified' emas. Qolgani: sahifalarni ochib qayta o'qish (tarmoq ruxsati kerak) va to'liqlik tanqidchisi.

2026-12-24 · #3 aniqlik (yuqoridagi sonlarga tuzatish): 357 da'vodan 253 tasdiqlandi, 32 tuzatildi, 16 tasida manbalar zid, 56 tasi tasdiqlanmadi.

2026-12-25 · #3 davomi: (a) to'liqlik tanqidchisi va dosyelararo ziddiyat tekshiruvchisi hamma dosyeni o'qiydi; (b) tarmoq ruxsati berilsa, asosiy da'volar manba sahifasining o'zidan qayta o'qiladi; (c) muhim bo'shliqlar bo'yicha qo'shimcha qidiruv.

2026-12-24 · #3 done. (Aniqlik: yuqoridagi '2026-12-25' sanali yozuv aslida 2026-12-24 kuni yozilgan.) Tekshiruv ikki bosqichda o'tdi. 1) 357 ta asosiy da'vo qidiruv natijalari bo'yicha tekshirildi. 2) Tarmoq ruxsati berilgach (bulut muhiti 'academic_with_real_life': 20 ta sayt, 18 tasi ochiladi; www.moe.gov.cn va www.destatis.de ochilmaydi) 01-11 dosyelarda 408 ta da'vo manba sahifasining o'zidan o'qildi, 63 tasi tuzatildi. To'liqlik tanqidchisi topgan bo'shliqlar bo'yicha uchta yangi dosye yozildi va mustaqil tekshirildi (108 ta da'vo sahifadan o'qildi, 29 tasi tuzatildi): 12 - O'zbekistonda laboratoriya puli va qonun; 13 - sanoat kuchsiz joyda daromadga bog'langan institutlar; 14 - uchta pilot tayanchi. Dosyelararo ziddiyatlar uch marta tekislandi (125 + 53 + 39 ta almashtirish). Hamma 14 dosyening status satri 'verified 24 December 2026'; qavsda nechta da'vo qanday tekshirilgani yozilgan. Bu tanlab tekshirish: tasdiqlanmagan da'volar matnda [unverified] deb belgilangan, ochilmagan manbalar har bir dosyening Verification log oxirida sanalgan.

2026-12-24 · #4 va #5 uchun eslatma. Yangi dosyelar qo'llanmalarga shunday kiradi: 12 -> doc-5 va doc-6; 13 -> doc-4 va doc-6; 14 -> doc-6 va doc-7. #4 da hisobga olinadigan topilmalar: (1) uchala pilot tayanchi bo'yicha hozircha tadqiqot shartnomasi, qabul qilingan talabalar yoki o'lchangan natija topilmadi (14); (2) daromadga bog'langan qoida tadqiqot sotib oladigan firmalarsiz ishlagan holat topilmadi (13; Koreya va Tayvan qaralmagan); (3) amaliy doktoranturani joriy etuvchi hujjat 2027-yil yanvarga belgilangan, PF-98 dagi 150% chegirma Soliq kodeksida yo'q, kodeksning 312-moddasi esa cheklovlar bilan 200% beradi (12, 14); (4) qaytuvchi olimlar uchun reintegratsiya granti qonunda bor (VM 260-qarori, PQ-390 yo'l xaritasi), lekin miqdori, shartlari va tanlovi topilmadi (08, 10); (5) top-300 universitet PhD darajasi 2026-05-01 dan ekspertizasiz tan olinadi (VM 161-qarori; 08, 09, 10). Tanqidchining 11-bandi (stipendiyadan boshqa yo'llar, 2028-yildan keyingi yo'l) #4 ga qoldirildi. Hal bo'lmagan ziddiyatlar dosyelarda ikkala qiymat bilan yozilgan: Germaniya 2024 tadqiqot xarajati ulushi 3,13% yoki 3,17%; Fraunhofer institutlari 75 yoki 74; amaliy fanlar universitetlari 243 yoki 239; Forschungscampus boshlanishi 2011 yoki 2013; '增长1.9倍' talqini (1,9 yoki 2,9 baravar); PF-98 stipendiyasining boshlanish sanasi; TTPU-PoliTo shartnomasi muddati. #4 boshlanishidan oldin @bekzod'dan so'raladi: PhD sohasi, o'qish yili, himoya sanasi, yoshi va stipendiya bo'yicha ishlab berish majburiyati bor-yo'qligi.
<!-- SECTION:NOTES:END -->
