# श्री जगन्नाथ वैदिक ज्योतिष 1.0.0
निजी परीक्षणका लागि। Play Store मा प्रकाशित नगर्ने।

## APK बनाउने (कम्प्युटरबाट सजिलो)
1. github.com मा **Private** repository बनाउनुहोस्।
2. यस फोल्डरभित्रका सबै फाइल (लुकेको `.github` समेत) upload वा git push गर्नुहोस्।
3. Actions → Build APK → पूरा भएपछि `jagannath-apk` डाउनलोड गरेर unzip गर्नुहोस्।

## फोनमा Install
`app-debug.apk` फोनमा पठाउनुहोस् → खोल्नुहोस् → "Install unknown apps" अनुमति दिनुहोस् → Install।

## नयाँ Update
1. `www/index.html` सम्पादन गर्नुहोस्।
2. `package.json` को version बढाउनुहोस् (1.0.1, 1.1.0 …), एपभित्रको संस्करण लेखाइ र CHANGELOG पनि।
3. Push गर्नुहोस्; नयाँ APK पुरानोमाथि install गर्नुहोस्। `debug.keystore` नहराउनुहोस्, नत्र पुरानो एप हटाउनुपर्छ (डाटा मेटिन्छ)।

## संरचना (अर्को Developer का लागि)
- सबै UI र गणना `www/index.html` मा: `sky`/`grahas` (सूर्य सिद्धान्त), `lagna`, `dashas`, `varg`, `views` (हरेक मेनु)।
- पात्रो/पर्व डाटा: `LEN`, `HOL`, `START` (२०८३ मात्र)।
- Backend र server database छैन। डाटा localStorage मा: `jagannath-settings` = सेटिङ र प्रोफाइल; `jagannath-kundali` = [{n: नाम, v: [साल, महिना, गते, घण्टा, मिनेट, स्थान]}]।
- बाह्य सेवा: nepali-date-converter@3.4.0 (jsDelivr), Google Fonts। API key छैन।
- मन्त्र/विधि थप्न: `views['मन्त्र']` र `KK` array। प्रमाणित स्रोत मात्र।

## बाँकी
आधिकारिक पञ्चाङ्ग डाटा र गणना मिलान, २०८४+ पात्रो, पूरा पूजा विधि र स्तोत्र, मुहूर्त, राशिफल, AI सहायक, चन्द्रोदय, पूरा अनुवाद, पृष्ठभूमि सूचना, PDF, offline मिति लाइब्रेरी, बलियो सुरक्षा, iOS build, release signing।
