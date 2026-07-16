# Staging Manual Testing Guide

Ye guide **Skolox staging** pe major flows test karne ke liye hai.  
Shuruaat URL: [https://staging.skolox.com/register](https://staging.skolox.com/register)

Language: **Roman Urdu** — buttons / menu names English hain jaise app pe dikhte hain.

---

## 1. Testing se pehle rules

1. Sirf **staging** use karo — production / real school data mat chhedo.
2. Apna personal password / bank / real paise mat dalo. Test email use karo (Gmail alias chalega, jaise `naam+test1@gmail.com`).
3. Notebook / phone notes mein likh lo:
  - Email
  - Username
  - Password
  - School naam
  - School subdomain (jaise `myschooltest`)
4. Flows **is order** mein karo — pehle account, phir school, phir students, phir fees, phir settings / users / reports.
5. Har flow ke baad Google Doc mein short note ya screenshot.
6. Agar koi menu **dikhe hi nahi**, Google Doc mein likho: “Menu missing — shayad plan/feature gate”. Ye hamesha bug nahi hota.



### Severity (kitna serious?)


| Level       | Matlab                                                                 |
| ----------- | ---------------------------------------------------------------------- |
| **Blocker** | Aage nahi badh sakte (register fail, school create fail, wizard stuck) |
| **Major**   | Feature kaam nahi karta, lekin dusri cheezen chal sakti hain           |
| **Minor**   | Text / layout / chhota UI masla — kaam ho jata hai                     |


---



## 2. Google Doc mein error / mistake kaise likhein



### Doc setup (ek dafa)

1. Google Drive pe naya Doc banao — title: `Skolox Staging Bugs — [tumhara naam] — [date]`
2. Top pe **Daily Summary** heading rakho (roz 3–5 lines).
3. Neeche **Bugs** heading — har bug alag section.



### Har bug ke liye ye template copy-paste karo

```
### BUG-001 — short title (example: Register pe password mismatch message nahi aaya)

Date / time: 16 Jul 2026, 11:30 PM
Flow name: Register
Page URL: https://staging.skolox.com/register
Severity: Major

Steps (maine ye kiya):
1. ...
2. ...
3. ...

Expected (kya hona chahiye tha):
- ...

Actual (kya hua):
- ...
- Error text (agar dikha): "...."

Screenshot:
[yahan Ctrl+V se image paste karo]

Notes:
- Har baar fail / kabhi kabhi fail?
- Browser: Chrome / Edge — version agar pata ho
```



### Likhne ke tips

- Har bug **alag heading** — BUG-001, BUG-002…
- Pehle **steps**, phir expected vs actual — bina steps ke bug samajh nahi aata.
- Screenshot: Windows pe `Win + Shift + S` → select → Doc mein paste.
- Red error text **exact** copy karo.
- Agar sirf layout tootay (button overlap, blank white page) — woh bhi likho.
- Same cheez do dafa try karo; agar ek dafa fail ek dafa pass → “kabhi kabhi fail” likho.



### Daily Summary example (Doc ke top pe)

```
16 Jul 2026
- Register + school create OK
- New Admission OK
- Bulk Admissions pe form save fail (BUG-003)
- Reports open hue, data empty (OK lagta hai)
```

---



## 3. Testing order (map)

1. Register → email activate → login
2. Account → New School
3. Onboarding wizard → Dashboard
4. New Admission + Bulk Admissions
5. Enrollment Hub + Bulk enrollment
6. Invoice → Payment → Attendance
7. Recurring items + Scholarships
8. School Settings (saari major)
9. Approvals + Invite users + Roles + Role assignment
10. Reports

School banne ke baad URLs is tarah hoti hain:  
`https://[tumhari-subdomain].staging.skolox.com/...`

---



## 4. Flow A — Account & school start



### Flow 1: Register

**URL:** [https://staging.skolox.com/register](https://staging.skolox.com/register)

**Steps**

1. Page kholo — brand / Register form dikhna chahiye.
2. Optional: First name, Last name, mobile/WhatsApp.
3. Agar checkbox **I have different Whatsapp number** on karo to WhatsApp field dikhe.
4. Email, Username, Password, Confirm password bharo.
5. Terms checkbox tick karo.
6. **Register** dabao.
7. (Optional smoke) Google / Facebook button — sirf dekh lo khulta hai ya nahi; force mat karo agar login mushkil ho.

**Ensure**

- [ ] Weak password pe clear message
- [ ] Confirm password galat ho to mismatch dikhe
- [ ] Already used email/username pe error
- [ ] Success ke baad login / “check email” type message
- [ ] Page crash / blank / 500 nahi

---



### Flow 2: Email activate + login

**Steps**

1. Test email inbox / spam check karo.
2. Activation link pe click → activate hone ka message.
3. [https://staging.skolox.com/login](https://staging.skolox.com/login) pe email/username + password se login.
4. `/account` (member account) pe pohanchna chahiye.

**Ensure**

- [ ] Bina activate kiye login fail / clear message
- [ ] Activate ke baad login success
- [ ] Account page load hoti hai

**Agar email na aaye:** Google Doc mein Blocker likho (time, email address, screenshot). Resend activation try karo agar link dikhe.

---



### Flow 3: Create school (New School)

**Menu / URL:** Account se **New School** → `https://staging.skolox.com/newschool`

**Steps**

1. School **name** likho (test naam, jaise `Bhai Test School`).
2. **Subdomain** choose karo (6–20 letters/numbers/hyphen; unique). Availability check wait karo.
3. Mobile (Pakistan format) bharo — required.
4. Country / province / city / address bharo.
5. Submit / Create.
6. Redirect hona chahiye: `https://[subdomain].staging.skolox.com/welcome-to-institute`

**Ensure**

- [ ] Taken subdomain pe error
- [ ] Success pe welcome wizard khule
- [ ] Free plan pehle zaroori nahi — school create ke baad chalna chahiye

Notebook mein subdomain **zaroor** likho.

---



### Flow 4: Onboarding wizard

**URL:** `https://[subdomain].staging.skolox.com/welcome-to-institute`

**Steps**

1. **Welcome** step — school profile / timezone / currency / dates jo mangta ho — Save.
2. **Classes** step — classes/sections confirm — Save (yahan background setup ho sakti hai).
3. **Fees** step — fee products — Save.
4. **Finish** — Dashboard / next CTA choose karke complete karo.
5. School **Dashboard** open hona chahiye.

**Ensure**

- [ ] Wizard complete ke baad side menu (Student Information, Invoice, …) dikhe
- [ ] Incomplete wizard pe doosre pages wapas welcome pe bhej sakte hain (ye expected ho sakta hai)
- [ ] Agar “retry / recovery” dikhe — Retry try karo; fail ho to Blocker likho

---



## 5. Flow B — Admissions & enrollments



### Flow 5: New Admission

**Menu:** Student Information → **New Admission**  
**URL:** `/student-information/new-admission`

**Steps**

1. Form kholo.
2. Student ke zaroori fields bharo (naam, etc. — jo required * dikhe).
3. Save / Submit.
4. Student Information → **Admissions** list mein naya record dhoondo.

**Ensure**

- [ ] Success message / list mein entry
- [ ] Required field khali chhodne pe validation
- [ ] Page crash nahi

---



### Flow 6: Bulk Admissions

**Important:** Side menu mein alag item **nahi**.  
**New Admission** page pe upar button **Bulk Admissions** → `/student-information/bulk-admissions`

**Steps**

1. New Admission pe jao → **Bulk Admissions** button.
2. Form / rows ke mutabiq **2–3** test students add karo (instructions page pe follow karo).
3. Submit / Process.
4. Admissions list mein multiple naye records check karo.

**Ensure**

- [ ] Ek se zyada students create hon
- [ ] Partial fail pe clear message (kaun si row fail)
- [ ] Crash / stuck loading nahi

---



### Flow 7: Enrollment Hub (single / normal enroll)

**Menu:** Student Information → **Enrollment Hub**  
**URL:** `/student-information/enroll-students-hub`

**Steps**

1. Enrollment Hub kholo.
2. Admission / student select karo jo abhi enroll nahi.
3. Program / Class / Batch (Section) choose karo.
4. Enroll / Apply.
5. Student Information → **Enrolled Students** mein student dikhe.

**Ensure**

- [ ] Enrolled list mein naam / class sahi
- [ ] Unauthorized / error pe clear message
- [ ] Student profile open ho (crash na ho)

---



### Flow 8: Bulk enrollment

**Important:** Alag menu item **nahi**.

**Steps**

1. Student Information → **Admissions**.
2. Kai admissions **select** karo (checkbox).
3. Enrollment Hub open / queue / **Apply all** jaisa button jo UI dikhaye — follow karo.
4. Ya Enrollment Hub mein queue bana ke **Apply all**.
5. Enrolled Students mein multiple students verify karo.

**Ensure**

- [ ] Kai students ek saath enroll
- [ ] Fail hone wali row ka message clear ho
- [ ] List refresh ke baad status update

---



## 6. Flow C — Invoice, payment, attendance



### Flow 9: Generate Invoice

**Menu:** Invoice System → **Generate Invoice**  
**URL:** `/invoice-system/generate`

**Steps**

1. Page kholo.
2. Student / payer search karke select karo.
3. Fee / line items add karo (onboarding fees ya shop products).
4. Save / Generate.
5. Invoice System → **Search Invoices** mein invoice dhoondo.

**Ensure**

- [ ] Amount currency symbol ke sath sahi dikhe (toota HTML / ajeeb code na dikhe)
- [ ] Invoice list mein naya invoice
- [ ] Invoice open / print try karo (agar button ho)

---



### Flow 10: Record Payment + receipt

**Menu:** Finance → **Record Payments**  
**URL:** `/finance/payments/new/invoice`  
(ya invoice page se Record Payment)

**Steps**

1. Invoice choose karo jiska balance pending ho.
2. Amount + payment method bharo.
3. Submit.
4. Finance → **Payments** list mein payment dikhe.
5. Receipt / print / download try karo (agar available ho).

**Ensure**

- [ ] Payment success message
- [ ] Invoice balance update (paid / partial)
- [ ] Money formatting theek
- [ ] Print/PDF crash na kare

---



### Flow 11: Mark Attendance

**Menu:** **Mark Attendance**  
**URL:** `/mark-attendance`

**Steps**

1. Landing pe class / batch select karo.
2. Date select karo (aaj).
3. Students ko Present / Absent mark karo (ya Mark all present).
4. Save.
5. Page reload / wapas same batch — marks save hon.

**Ensure**

- [ ] Sirf enrolled students list mein
- [ ] Save ke baad data rahe
- [ ] Crash nahi

---



### Flow 12: Recurring items (Recurring Management)

**Menu:** Invoice System → **Recurring Management**  
**URL:** `/invoice-system/recurring-invoice-items`

**Steps**

1. List page kholo.
2. Naya recurring item / form open karo (Add / Form).
3. Student/entity + fee item + schedule fields bharo (jo required hon).
4. Save.
5. List mein naya item dikhe; Edit / Toggle active try karo agar buttons hon.

**Ensure**

- [ ] Create success
- [ ] List update
- [ ] Galat data pe validation
- [ ] Preview (agar ho) crash na kare

---



### Flow 13: Scholarships

**Menu:** Scholarships → **Dashboard** / **New Scholarship**  
**URLs:** `/concessions/` · `/concessions/setup-new`  
**Note:** Agar menu na dikhe → Doc mein “feature gate?” likho, skip OK.

**Steps**

1. Dashboard open — page load.
2. **New Scholarship** — form bharo (naam, rules, jo mangta ho).
3. Save.
4. Dashboard / list mein scholarship dikhe.
5. (Optional) Student pe apply karne ka option ho to ek student pe try karo.

**Ensure**

- [ ] Create / list OK
- [ ] Amounts / percentages sensible dikhein
- [ ] Crash nahi

---



## 7. Flow D — School Settings (saari major)

**Kaise test karna hai (har item pe same pattern):**

1. Settings (gear) icon kholo.
2. Section open karo.
3. Page load check (crash?).
4. Chhota sa safe change karo (text / toggle) — **Save**.
5. Page reload — change save hua?
6. Galat / khali required pe error dikhe?

Agar koi item menu mein na ho → Doc note + skip.

### Basic Settings


| Item                 | Menu path                               | Ensure                                            |
| -------------------- | --------------------------------------- | ------------------------------------------------- |
| General              | Settings → Basic Settings → **General** | School info / timezone / currency save            |
| Branches Setup       | → **Branches Setup**                    | Branch list dikhe; (optional) dekh lo create form |
| Academic Years       | → **Academic Years**                    | List / add year smoke                             |
| Accounting Years     | → **Accounting Years**                  | List open                                         |
| Approvals (settings) | → **Approvals**                         | Page open (feature gate mumkin)                   |
| Attendance           | → **Attendance**                        | Settings save                                     |




### Offered Education


| Item                              | Menu path                              | Ensure                              |
| --------------------------------- | -------------------------------------- | ----------------------------------- |
| Setup Programs (ya Setup Classes) | Offered Education → **Setup Programs** | Program/class list; ek naya add try |
| Setup Batches (ya Setup Sections) | → **Setup Batches**                    | Batch program se link               |
| Manage Course/Subjects            | → **Manage Course/Subjects**           | Page + optional add                 |
| Manage Course Materials           | → **Manage Course Materials**          | Page open smoke                     |




### Admissions (settings)


| Item              | Menu path                          | Ensure                                  |
| ----------------- | ---------------------------------- | --------------------------------------- |
| Admission Process | Admissions → **Admission Process** | Page load / save                        |
| Registration Form | → **Registration Form**            | Form fields dikhein; chhota change save |




### Finance (settings)


| Item              | Menu path                    | Ensure                                    |
| ----------------- | ---------------------------- | ----------------------------------------- |
| Finance Basics    | Finance → **Finance Basics** | Page + save                               |
| Chart of Accounts | → **Chart of Accounts**      | Accounts list dikhe                       |
| Setup Defaults    | → **Setup Defaults**         | Page + save                               |
| Setup Taxes       | → **Setup Taxes**            | Agar dikhe to open (taxes off ho to skip) |
| Payment Methods   | → **Payment Methods**        | Methods list; optional add                |




### Shops, Templates, Notifications


| Item                  | Menu path                                     | Ensure                       |
| --------------------- | --------------------------------------------- | ---------------------------- |
| Manage Shops          | Shops & Services → **Manage Shops**           | List / open                  |
| Manage Product        | → **Manage Product**                          | Agar shop set ho to products |
| Printable Templates   | Reports & Templates → **Printable Templates** | List; ek template preview    |
| All Events & Channels | Notifications → **All Events & Channels**     | Page open (smoke)            |


**Settings ensure (overall)**

- [ ] Har open page pe 500 / blank nahi
- [ ] Save ke baad data rahe
- [ ] Branch switcher (agar top pe ho) try — lists us branch ke mutabiq

---



## 8. Flow E — Approvals, invite users, roles



### Flow 15: Approvals

**Menu:** Approvals → **Pending Approval Requests**  
**URL:** `/approvals/pending-list`  
**Note:** Feature gate mumkin — menu na dikhe to Doc note.

**Steps**

1. Pending list kholo.
2. Agar koi request ho → open → Approve / Reject (jo UI allow kare) carefully.
3. Agar list khali ho:
  - Settings → Approvals dekh lo enabled hai?
  - Ya admission / expense jaisa flow try karo jo approval maangta ho.
4. **My Approval Requests** / **Search Approval Request** bhi open karke smoke test.

**Ensure**

- [ ] Lists load
- [ ] Action ke baad status change
- [ ] Crash nahi

---



### Flow 16: Invite Portal User

**Menu:** Settings → App's users & roles → **Invite Portal User**  
**URL:** `/settings/app-users/invite`  
**Note:** Aksar **owner-only**. Dusra test email use karo.

**Steps**

1. Invite form kholo.
2. Naye user ka email / username / zaroori fields bharo.
3. Role select karo (agar dropdown ho).
4. Invite / Save.
5. School Users list mein invited user dikhe (ya email invite message).

**Ensure**

- [ ] Duplicate email pe clear error
- [ ] Success message
- [ ] (Optional) Invite email aaye — spam check

---



### Flow 17: New Role (Create Role)

**Menu:** Settings → App's users & roles → **Roles and Permissions**  
**URL:** `/settings/app-roles`

**Steps**

1. Roles list kholo.
2. **Create Role** (ya similar button).
3. Role name likho (jaise `Bhai Tester Role`).
4. Kuch permissions tick karo (zyada mature / dangerous permissions avoid — sirf View waghera).
5. Save.
6. List mein naya role dikhe.

**Ensure**

- [ ] Role create success
- [ ] Permissions save
- [ ] Edit role dubara open ho

---



### Flow 18: Role assignment

**Menu:** Settings → App's users & roles → **School Users (Owner)**  
**URL:** `/settings/app-users/`

**Steps**

1. Users list kholo.
2. Invited / test user pe **Change roles** (ya similar).
3. Naya role assign karo → Save.
4. (Optional best check) Us user se alag browser / incognito login:
  - Jo permission di → menu dikhe
  - Jo nahi di → menu hide ya Unauthorized

**Ensure**

- [ ] Role assign save ho
- [ ] User list pe updated role dikhe
- [ ] Galat access pe clear unauthorized (crash nahi)

---



## 9. Flow F — Reports

**Menu:** **Reports**  
Har report pe: open → filters/date (agar hon) apply → table/empty state dekho → crash?


| Report               | Menu label                 | URL                     |
| -------------------- | -------------------------- | ----------------------- |
| Collections          | Reports → **Collections**  | `/reports/collections`  |
| Payments             | → **Payments**             | `/reports/payments`     |
| Defaulters           | → **Defaulters**           | `/reports/defaulters`   |
| Cash & Bank Movement | → **Cash & Bank Movement** | `/reports/cash-in-out`  |
| Expense Analysis     | → **Expense Analysis**     | `/reports/expenses`     |
| Enrollments          | → **Enrollments**          | `/reports/enrollments`  |
| Notifications        | → **Notifications**        | `/reports/notification` |
| Shop & Sales         | → **Shop & Sales**         | `/reports/sales`        |


**Ensure (har report)**

- [ ] Page load (spinner forever na phanse)
- [ ] Empty data OK hai — lekin error page nahi
- [ ] Amounts formatting theek (agar numbers hon)
- [ ] Filter change pe page tootay nahi
- [ ] Menu missing → Doc mein “feature gate?” 

**Tip:** Pehle invoice + payment bana chuke ho to Collections / Payments / Defaulters mein kuch data dikhna chahiye.

---



## 10. Har flow pe common checklist

Har time ye socho:

1. Page **crash / blank / 500** to nahi?
2. Success ke baad **list / dashboard** mein naya data dikha?
3. Paise / amounts **currency** ke sath sahi?
4. Galat input pe **samajhne wala error**?
5. Logout → login dubara **kaam** karta hai?
6. Doosre school / galat URL try mat karo bina bataaye — agar accidentally cross-school data dikhe to **Blocker** likho.

---



## 11. Day end — kya pehle report karna hai

Pehle Google Doc mein ye blockers / majors upar rakho:

1. Register / activation / login fail
2. School create fail / wrong redirect
3. Onboarding wizard stuck
4. Admission / bulk / enroll bilkul kaam na kare
5. Invoice / payment save fail
6. Settings save fail jo school tode
7. Invite / roles assign se access toot jaye

Minor typos / spacing baad mein theek — pehle kaam tootna report karo.

---



## 12. Quick reference — important URLs


| Step              | URL                                                     |
| ----------------- | ------------------------------------------------------- |
| Register          | `https://staging.skolox.com/register`                   |
| Login             | `https://staging.skolox.com/login`                      |
| Account           | `https://staging.skolox.com/account`                    |
| New School        | `https://staging.skolox.com/newschool`                  |
| Wizard            | `https://[sub].staging.skolox.com/welcome-to-institute` |
| New Admission     | `/student-information/new-admission`                    |
| Bulk Admissions   | `/student-information/bulk-admissions`                  |
| Enrollment Hub    | `/student-information/enroll-students-hub`              |
| Enrolled Students | `/student-information/enrollments`                      |
| Generate Invoice  | `/invoice-system/generate`                              |
| Recurring         | `/invoice-system/recurring-invoice-items`               |
| Record Payment    | `/finance/payments/new/invoice`                         |
| Scholarships      | `/concessions/`                                         |
| Pending Approvals | `/approvals/pending-list`                               |
| Invite User       | `/settings/app-users/invite`                            |
| Roles             | `/settings/app-roles`                                   |
| School Users      | `/settings/app-users/`                                  |


`[sub]` = tumhari school subdomain.

---

**Shukriya!** Jo bhi confusing lage — Google Doc mein sawaal bhi likh sakte ho (“ye button kya karta hai?”). Testing ka matlab broken cheezen dhoondna hai, app “perfect” dikhana nahi.
