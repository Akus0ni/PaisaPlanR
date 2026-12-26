# PaisaPlan

Salary ko char hisson mein baanto, kharcha track karo, aur chhe mahine ka emergency fund
khada karo. Windows aur Android — dono ke liye, ek hi app.

**[Latest version download karo →](https://github.com/Akus0ni/PaisaPlanR/releases/latest)**

Ye repo sirf releases ke liye hai. Har release mein dono files hoti hain: Windows ka `.msi`
aur Android ka `.apk`.

---

## Formula

Har mahine ki salary char hisson mein jaati hai:

| Hissa | Kitna | Kis liye |
| --- | --- | --- |
| **Zaroorat** | 50% | Ghar, khana, bill, travel — jo rukega nahi |
| **Invest** | 25% | SIP, stocks, jo paisa kaam pe lagta hai |
| **Emergency** | 15% | Chhe mahine ka backup, alag rakha hua |
| **Mauj-Masti** | 10% | Bina guilt ke kharch karne wala hissa |

₹70,000 ki salary par ye 35,000 / 17,500 / 10,500 / 7,000 banta hai. Apna plan badalna ho
to Plan screen se badal lo — app default formula par chalta hai, zabardasti nahi karta.

## Kya-kya hai

- **Kharcha do tap mein** — har screen par **+**, amount likho, category ka icon dabao. Bas. Aamdani
  bhi wahin se, upar **Aamdani** chun ke.
- **Ghar** — kharch ke liye kitna bacha, aur roz kitna kar sakte ho. Aane wale bill pehle hi
  hata ke.
- **Kharcha** — kya kahan gaya, din ke hisaab se.
- **Insights** — paisa kahan gaya, kis din gaya, aur kya theek karna hai.
- **Plan** — mahina plan ke hisaab se chal raha hai ya nahi, aur ant tak kitna ho sakta hai.
  Aamdani, khaate, emergency fund aur invest bhi yahin se.
- **Settings** — categories apne icon ke saath, buckets, har baar wale bill, 21 theme, backup, aur sab
  data mitane ka button.

---

## Windows par kaise lagayein

1. Latest release se `PaisaPlan-<version>-win-x64.msi` download karo.
2. File par double-click karo.
3. Windows "protected your PC" dikhaye to **More info → Run anyway** dabao. Installer signed
   nahi hai, isliye Windows pehli baar sawal karta hai.
4. Next, next, install. Admin ki zaroorat nahi — app tumhare apne user ke liye lagta hai
   (`%LocalAppData%\Programs\PaisaPlan`).

Start menu mein PaisaPlan mil jayega.

**Windows 10 (1809 ya uske baad) aur Windows 11 chahiye, 64-bit.**

### Upgrade

Naya `.msi` chala do. Purana version apne aap hat ke naya lag jata hai — pehle uninstall
karne ki zaroorat nahi. Data waise ka waisa rehta hai.

### Uninstall

Settings → Apps → PaisaPlan → Uninstall.

Tumhara data **nahi** mitta — wo install folder ke bahar rehta hai, isliye uninstall usko
haath nahi lagata. Poori tarah safai chahiye to `%LocalAppData%\User Name\com.paisaplan.app`
khud delete kar do.

---

## Android par kaise lagayein

1. Latest release se `PaisaPlan-<version>.apk` phone par download karo.
2. File par tap karo.
3. Android "unknown apps" ki permission maangega — jis app se download kiya (Chrome, Files),
   usko allow kar do.
4. Install.

**Android 7.0 (API 24) ya uske baad chahiye.**

### Upgrade

Naya `.apk` purane ke upar install kar do. Data rehta hai.

**2.4.0 se pehle ke versions se aa rahe ho to ek baar ye karna padega.** Us waqt tak har
release apni alag signing key ke saath ban raha tha, isliye naya APK purane ke upar chadhta
hi nahi tha — **"App not installed"** wahi tha. 2.4.0 se key fix hai, aur uske baad ke
saare upgrade seedhe upar lag jate hain.

Sirf ek baar, isi kram mein:

1. Purana app kholo → **Settings → Backup nikalo**, aur file safe jagah rakho.
2. Purana app **uninstall** karo.
3. Naya `.apk` install karo.
4. **Settings → Import** → wahi file wapas le aao.

Step 1 chhoda to hisaab chala jayega — uninstall data ke saath jata hai.

Iske baad bhi kabhi "App not installed" aaye to yahi chaar step phir se chalte hain, par
aisa hona ab nahi chahiye.

---

## Tumhara data tumhare paas rehta hai

Na hamara koi account, na login, na server. Sab kuch device ke andar hi likha jata hai, aur
app bina internet ke chalti hai.

Internet sirf ek cheez ke liye lagta hai, aur wo bhi tabhi jab tum khud chalu karo: Google
Drive sync.

### Google Drive sync (Android, 3.3.0 se)

**Settings → Google Drive sync → Google Drive jodo.** Har phone par wahi account jodo, aur sab
par ek hi hisaab rahega. Ek par jo likha, badla ya hataya, wo doosre par app kholte hi dikhega.
Phone kho jaye, tab bhi hisaab Drive mein hai.

File tumhare apne Google Drive mein jaati hai, PaisaPlan folder mein. App ko sirf apni banayi
files dikhti hain, baaki Drive nahi. File par alag lock nahi hota: jo tumhara Google account
khol sake, wo ise bhi khol sakta hai.

**Sab phone par ek hi version rakho.** Ek par naya version aa gaya to purane wale ka sync ruk jaata
hai, aur wo khud batata hai ki update karna hai. Hisaab dono par surakshit rehta hai. Windows par
sync abhi nahi hai.

Ye nahi jodoge to **backup tumhari zimmedari hai**, neeche wale tarike se.

Poori baat, angrezi mein: [Privacy policy](PRIVACY.md).

### Backup aur transfer

Settings screen se ek `.smt` file export hoti hai — usmein poora hisaab hota hai. Chaho to
passphrase laga do; tab file AES-GCM se encrypt hoti hai aur bina passphrase ke khulti hi
nahi.

Doosre device par wahi file import kar lo. Do tarike hain:

- **Merge** — jo naya hai wo add hota hai, jo yahan likha hai wo chhoota nahi. Ek hi file do
  baar import kar do to kuch double nahi hota. Naye phone par khaate apne naam aur balance ke
  saath aate hain.
- **Sab replace karo** — file ki baat aakhri maani jaati hai, aur yahan ka hisaab chala jaata
  hai.

Dono se pehle app dikhata hai ki file mein kya hai, kitne khaate, aur sab mila kar kitna. Purane
phone ke Khaate se mila lo.

Phone se laptop par, ya laptop se naye phone par — dono taraf ek jaisa chalta hai.

### Sab data mitana

**Settings → Sab data mitao** (3.3.0 se) is device ka poora hisaab mita kar app ko naya jaisa kar
deta hai. Google Drive ka hisaab aur doosre phone waise hi rehte hain. Ye wapas nahi aata, isliye
pehle poochta hai aur wahin se backup banane deta hai.

---

## Disclaimer

Ye app aur iska content sirf seekhne ke liye hai — ye professional financial advice nahi
hai. Invest karne se pehle apni research karo ya kisi qualified financial advisor se baat
karo.

---

Made by [AkuS0ni](https://akus0ni.github.io/)
