# 🇮🇳 bharat-utils

**भारतीय डेव्हलपर्ससाठी छोटे, zero-dependency मदतनीस.** PAN, GSTIN, IFSC, UPI आणि Aadhaar चे फॉरमॅट तपासा, ₹ लाख आणि कोटींमध्ये मांडा, भारतीय आर्थिक वर्षांसोबत काम करा, आणि बरेच काही.

[![CI](https://github.com/Yogeshwaran73/bharat-utils/actions/workflows/ci.yml/badge.svg)](https://github.com/Yogeshwaran73/bharat-utils/actions/workflows/ci.yml)
![License: MIT](https://img.shields.io/badge/license-MIT-green)
![PRs welcome](https://img.shields.io/badge/PRs-welcome-brightgreen)

भाषा: [English](README.md) · मराठी

> 🙌 **पहिल्यांदा योगदान देणाऱ्यांचे स्वागत आहे!** खालील प्रत्येक कार्य हे एक छोटे, स्वतंत्र [good first issue](https://github.com/Yogeshwaran73/bharat-utils/issues?q=is%3Aissue+is%3Aopen+label%3A%22good+first+issue%22) आहे. बहुतेकांना 10–20 मिनिटे लागतात. [CONTRIBUTING.md](CONTRIBUTING.md) पहा.

## स्थापना

```bash
npm install bharat-utils
```

## वापर

```ts
import { isValidPincode, isValidPAN, formatINR, getFinancialYear } from "bharat-utils";

isValidPincode("110001");          // true
isValidPAN("ABCDE1234F");          // true
formatINR(1234567);                // "₹12,34,567.00"
getFinancialYear(new Date());      // "FY 2026-27"
```

## कार्ये

| Function | ते काय करते | Status |
|---|---|---|
| `isValidPincode` | 6-अंकी भारतीय PIN कोड तपासा | ✅ पूर्ण |
| `isValidPAN` | PAN कार्डचा फॉरमॅट तपासा | 🚧 [#1](https://github.com/Yogeshwaran73/bharat-utils/issues/1) |
| `isValidGSTIN` | GST क्रमांक checksum सह तपासा | 🚧 [#2](https://github.com/Yogeshwaran73/bharat-utils/issues/2) |
| `isValidIFSC` | IFSC कोड तपासा | 🚧 [#3](https://github.com/Yogeshwaran73/bharat-utils/issues/3) |
| `isValidIndianMobile` | भारतीय मोबाईल क्रमांक तपासा | 🚧 [#4](https://github.com/Yogeshwaran73/bharat-utils/issues/4) |
| `isValidAadhaar` | Aadhaar फॉरमॅट Verhoeff checksum सह तपासा | 🚧 [#5](https://github.com/Yogeshwaran73/bharat-utils/issues/5) |
| `isValidUPI` | UPI ID फॉरमॅट तपासा | 🚧 [#6](https://github.com/Yogeshwaran73/bharat-utils/issues/6) |
| `isValidVehicleNumber` | वाहन नोंदणी क्रमांक तपासा | 🚧 [#7](https://github.com/Yogeshwaran73/bharat-utils/issues/7) |
| `isValidVoterID` | Voter ID (EPIC) फॉरमॅट तपासा | 🚧 [#8](https://github.com/Yogeshwaran73/bharat-utils/issues/8) |
| `isValidTAN` | TAN फॉरमॅट तपासा | 🚧 [#9](https://github.com/Yogeshwaran73/bharat-utils/issues/9) |
| `isValidCIN` | कंपनी CIN फॉरमॅट तपासा | 🚧 [#10](https://github.com/Yogeshwaran73/bharat-utils/issues/10) |
| `isValidHSN` | HSN/SAC कोड फॉरमॅट तपासा | 🚧 [#11](https://github.com/Yogeshwaran73/bharat-utils/issues/11) |
| `formatINR` | संख्या भारतीय रुपयांत मांडा | 🚧 [#12](https://github.com/Yogeshwaran73/bharat-utils/issues/12) |
| `toLakhCrore` | संख्या लाख/कोटी शब्दांत बदला | 🚧 [#13](https://github.com/Yogeshwaran73/bharat-utils/issues/13) |
| `numberToWordsIndian` | संख्या शब्दांत (भारतीय पद्धत) | 🚧 [#14](https://github.com/Yogeshwaran73/bharat-utils/issues/14) |
| `toDevanagariDigits` | 0-9 देवनागरी अंकांत बदला | 🚧 [#15](https://github.com/Yogeshwaran73/bharat-utils/issues/15) |
| `fromDevanagariDigits` | देवनागरी अंक 0-9 मध्ये बदला | 🚧 [#16](https://github.com/Yogeshwaran73/bharat-utils/issues/16) |
| `formatIndianMobile` | भारतीय मोबाईल क्रमांक छान मांडा | 🚧 [#17](https://github.com/Yogeshwaran73/bharat-utils/issues/17) |
| `maskAadhaar` | दाखवण्यासाठी Aadhaar क्रमांक झाका | 🚧 [#18](https://github.com/Yogeshwaran73/bharat-utils/issues/18) |
| `maskPAN` | दाखवण्यासाठी PAN क्रमांक झाका | 🚧 [#19](https://github.com/Yogeshwaran73/bharat-utils/issues/19) |
| `formatIndianDate` | तारीख DD/MM/YYYY मध्ये मांडा | 🚧 [#20](https://github.com/Yogeshwaran73/bharat-utils/issues/20) |
| `STATES` | भारतीय राज्ये व केंद्रशासित प्रदेशांची यादी | 🚧 [#21](https://github.com/Yogeshwaran73/bharat-utils/issues/21) |
| `getStateFromGSTIN` | GSTIN वरून राज्याचे नाव मिळवा | 🚧 [#22](https://github.com/Yogeshwaran73/bharat-utils/issues/22) |
| `getStateFromVehicleNumber` | वाहन क्रमांकावरून राज्य मिळवा | 🚧 [#23](https://github.com/Yogeshwaran73/bharat-utils/issues/23) |
| `getBankFromIFSC` | IFSC उपसर्गावरून बँकेचे नाव मिळवा | 🚧 [#24](https://github.com/Yogeshwaran73/bharat-utils/issues/24) |
| `toIST` | Date ला IST ISO स्ट्रिंगमध्ये बदला | 🚧 [#25](https://github.com/Yogeshwaran73/bharat-utils/issues/25) |
| `getFinancialYear` | भारतीय आर्थिक वर्षाचे लेबल मिळवा | 🚧 [#26](https://github.com/Yogeshwaran73/bharat-utils/issues/26) |
| `getFYQuarter` | भारतीय आर्थिक वर्षाचा तिमाही भाग मिळवा | 🚧 [#27](https://github.com/Yogeshwaran73/bharat-utils/issues/27) |

## गोपनीयता

येथील प्रत्येक तपासणी ही **स्थानिक पातळीवर चालणारी फॉरमॅट तपासणी** आहे. काहीही कुठेही पाठवले जात नाही, आणि PAN, Aadhaar किंवा GSTIN खरोखर अस्तित्वात आहे का, हे काहीही तपासत नाही. चाचण्या किंवा issues मध्ये खरे वैयक्तिक ID क्रमांक कधीही टाकू नका.

## योगदान

तुमच्या मदतीचे स्वागत आहे. [CONTRIBUTING.md](CONTRIBUTING.md) वाचा, एखादा खुला issue निवडा आणि PR पाठवा.

## योगदानकर्ते

योगदान दिलेल्या सर्वांचे आभार! ✨

<a href="https://github.com/Yogeshwaran73/bharat-utils/graphs/contributors">
  <img src="https://contrib.rocks/image?repo=Yogeshwaran73/bharat-utils" />
</a>

## परवाना

MIT
