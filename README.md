# Gym Automation System 🏋️

Gym ki fees, reminders aur hisaab — sab phone par. Register band, bhoolna band.

Ek free, single-file web app jo gym owners ke liye bana hai. Koi server nahi, koi
install nahi — bas `index.html` phone ke browser me kholo aur chalao. Data phone ke
browser (localStorage) me hi save rehta hai.

## Problem

Fees ka hisaab register/diary me rehta hai, kisne di kiski baaki — kisi ko yaad nahi.
Owner khud call karke fees maangta hai, members renew karna bhool jaate hain.

100 members × ₹1,500 fees — sirf 15 bhool gaye to **₹22,500 ka loss, har mahine.**

## Features

- **Member form** — naam, WhatsApp number, plan, start date, fees. Save hote hi
  welcome WhatsApp message ready.
- **3 expiry reminders** — expiry se 3 din pehle, expiry ke din, 3 din baad.
  UPI payment details ke saath ek tap me WhatsApp par bhejo.
- **Quick command** — `paid Rahul 1500` likho, plan renew aur payment record.
  `report` likho, poora live hisaab turant.
- **PIN dashboard** — total/active/expired members, mahine ka collection, baaki
  fees; baaki walon ko ek tap me Call/WhatsApp.
- **Counter QR poster** — PNG download karke counter par lagao; scan karne par
  member ka join message owner ke WhatsApp par aata hai.
- **Report** — aaj/mahine ka collection, baaki, plan-wise members, last payments;
  WhatsApp par bhejo ya copy karo.
- **Backup** — data export/import (JSON), demo data ek tap me.

## Demo

App kholo → **Demo dekho** (PIN `1234`) → 8 sample members ke saath poora
dashboard, teeno reminder states ke saath.

## Chalana kaise hai

1. `index.html` download karke phone/computer ke browser me kholo, ya
2. GitHub Pages on karo (Settings → Pages → Branch: `main`) aur link phone par
   kholo — "Add to Home screen" karne se app jaisa chalega.

Pehli baar setup me gym ka naam, owner WhatsApp number, UPI ID aur 4-digit PIN
set karo.

## Sach wali baat (limit)

Ye free version hai: reminder **ek tap se** WhatsApp par jata hai. Poora auto
(bina tap kiye message jana) chahiye to WhatsApp Cloud API + server (n8n jaisa
setup) lagega, jiska kharcha alag hoga. Data ek hi phone/browser me rehta hai,
isliye backup time-time par nikaalte raho.

## Pricing (gym owners ke liye)

Setup ₹3,000 (ek baar) + ₹1,000/month — pehla saal ₹15,000.

> Ek member bhi wapas aaya, toh paisa vasool.
