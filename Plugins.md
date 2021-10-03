# T3Pad - Plugins for Etherpad-Lite

Go to ->> [Home](https://github.com/T3Pad/etherpad-lite/wiki/Home) | [Index](https://github.com/T3Pad/etherpad-lite/wiki/Home#Index) |  [Plugins](https://github.com/T3Pad/etherpad-lite/wiki/Plugins)

In the Etherpad Universe, we have lots of plugins available and it is often hard to figure out which one still gets maintained, which hang up the etherpad, which have absolute paths and won't work on subdirectories, and and and ... Here we try to list those we can recommend and also those which might break your complete installation.

## A. Preparation for the Etherpad-Lite Installation
1. Load NPM 14.x `curl -sL https://deb.nodesource.com/setup_14.x | sudo -E bash -`
1. Install Nodejs `sudo apt install -y nodejs`
1. Create a folder `mkdir /opt/etherpad`
1. Create a user `

## B. Installation of Etherpad-Lite and its Plugins
Assuming that you have created already a folder, user and group called "etherpad" who owns all etherpad folders and files.

1. `cd /opt/etherpad`
1. `su etherpad`
1. `git clone --branch master git://github.com/ether/etherpad-lite.git`
1. `src/bin/installDeps.sh` (not needed when you start with `src/bin/run.sh`)
1. `src/bin/run.sh` (You shouldn't start Etherpad as root!)
   - Please type 'Etherpad rocks my socks' (or restart with the '--root'
argument) if you still want to start it as root:

## C. Basic Etherpad-Lite Install

* 
  -
  -
  -
  -

*  
  -
  -
  -
  -

## D. Recommended Etherpad-Lite Plugins
Run the following command in your Etherpad folder to get all of the features
### Etherpad Full Install as shown [here](https://github.com/ether/etherpad-lite#installation)
`npm install --no-save --legacy-peer-deps ep_headings2 ep_markdown ep_comments_page ep_align ep_font_color ep_webrtc ep_embedded_hyperlinks2`

* ep_align
  - 
  - Etherpad plugin to set left, center, right, or full justification for a paragraph
  - https://npmjs.org/package/ep_align
  - 

* ep_comments_page
  -
  -
  - https://npmjs.org/package/ep_comments_page
  - 

* ep_embedded_hyperlinks2
  -
  -
  - https://npmjs.org/package/ep_embedded_hyperlinks2
  - 

* ep_font_color
  -
  -
  - https://npmjs.org/package/ep_font_color
  - 

* ep_headings2
  -
  -
  - https://npmjs.org/package/ep_headings2
  -

* ep_markdown
  -
  -
  - https://npmjs.org/package/ep_markdown
  - 

* ep_webrtc
  -
  -
  - https://npmjs.org/package/ep_webrtc
  -

## E. Working Etherpad-Lite Plugins

* 
  -
  -
  -
  -

*  
  -
  -
  -
  -

## F. Etherpad-Lite Plugins with Incompatible License

Some plugins have an "All rights reserved" or "no License" or proprietary or another incompatible License to AGPL3/GPL3/GPL2/LGPL3 and therefore can't be used properly in an existing Open Source Project.

* ep_allmende (No License - All Rights Reserved!) - blocking and not working!
  -
  -
  - https://www.npmjs.com/package/ep_allmende 
  - https://framagit.org/almereyda/ep_allmende

* 
  -
  -
  -
  -

*  
  -
  -
  -
  -

## G. Etherpad-Lite Plugins -> 404 Error

Plugins where their git repository is causing a 404 and might not load or hang up your site 

* ep_dividing_lin
  -
  -
  - https://www.npmjs.com/package/ep_dividing_line - 404
  - https://github.com/Melody-wu/ep_dividing_line - 404

* ep_ice_hyperlinks 
  -
  -
  -
  - https://github.com/Melody-wu/ep_ice_hyperlinks - 404

* ep_ice_image_upload
  -
  -
  -
  - https://github.com/Melody-wu/ep_ice_image_upload - 404

* ep_ice_insert
  -
  -
  -
  - https://github.com/Melody-wu/ep_ice_insert - 404

* ep_ice_tables
  -
  -
  -
  - https://github.com/Melody-wu/ep_ice_tables - 404

* ep_imageconvert
  -
  -
  -
  - https://github.com/JohnMcLear/ep_imageconvert - 404 - hanging up the complete site!

## H. Etherpad-Lite Plugins -> empty repository
Plugins where their git repository is showing an empty repository and might not load or hang up your site 

* ep_ice_font_color
  -
  -
  -
  - https://github.com/Melody-wu/ep_ice_font_color - This repository is empty.

* ep_ice_font_size
  -
  -
  -
  - https://github.com/Melody-wu/ep_ice_font_size - This repository is empty.

* ep_ice_headings
  -
  -
  -
  - https://github.com/Melody-wu/ep_ice_headings - This repository is empty

## I. Outdated Etherpad-Lite Plugins -> Unmaintained Etherpad-Lite Plugins

* ep_adminpads
  -
  -
  - https://www.npmjs.com/package/ep_adminpads
  - 

## Important Note

This list is not a complete list and will be maintained according to our and your findings. You can submit your issues also in Thai, Burmese, Swahili, French, English, German, Chinese Trad, and Chinese Simple. And if you can speak and write another language here not listed feel free to add your comments too as we don't like to exclude qualified feedback only because it is not available in proper English!

ဤစာရင်းသည်ပြီးပြည့်စုံသောစာရင်းမဟုတ်ပါ၊ ကျွန်ုပ်တို့၏တွေ့ရှိချက်များနှင့်အညီထိန်းသိမ်းထားပါလိမ့်မည်။ မင်းရဲ့ပြသနာတွေကိုထိုင်း၊ ဗမာ၊ ဆွာဟီလီ၊ ပြင်သစ်၊ အင်္ဂလိပ်၊ ဂျာမန်၊ တရုတ်စကား၊ သင်ဤနေရာတွင်အခြားဘာသာစကား ပြော၍ ရေးသားနိုင်ပါက၎င်းသည်သင့်လျော်သောအင်္ဂလိပ်ဘာသာစကားဖြင့်မရနိုင်သောကြောင့်ကျွန်ုပ်တို့၏မှတ်ချက်များကိုလွတ်လပ်စွာထည့်နိုင်သည်။

Cette liste n'est pas une liste complète et sera maintenue selon nos et vos découvertes. Vous pouvez également soumettre vos numéros en thaï, birman, swahili, français, anglais, allemand, chinois traditionnel et chinois simple. Et si vous pouvez parler et écrire une autre langue non répertoriée ici, n'hésitez pas à ajouter vos commentaires car nous n'aimons pas exclure les commentaires qualifiés uniquement parce qu'ils ne sont pas disponibles dans un anglais correct !

Diese Liste ist keine vollständige Liste und wird nach unseren und Ihren Erkenntnissen gepflegt. Sie können Ihre Ausgaben auch in Thai, Burmesisch, Swahili, Französisch, Englisch, Deutsch, Chinesisch Trad und Chinesisch einfach einreichen. Und wenn Sie eine andere Sprache sprechen und schreiben können, die hier nicht aufgeführt ist, können Sie auch Ihre Kommentare hinzufügen, da wir qualifiziertes Feedback nicht ausschließen möchten, nur weil es nicht in richtigem Englisch verfügbar ist!

Orodha hii sio orodha kamili na itahifadhiwa kulingana na matokeo yetu na matokeo yako. Unaweza kuwasilisha maswala yako pia kwa Kithai, Kiburma, Kiswahili, Kifaransa, Kiingereza, Kijerumani, Jadi ya Wachina, na Kichina Rahisi. Na ikiwa unaweza kuzungumza na kuandika lugha nyingine hapa ambayo haijaorodheshwa jisikie huru kuongeza maoni yako pia kwani hatupendi kuwatenga maoni yaliyostahili tu kwa sababu hayapatikani kwa Kiingereza sahihi!

รายการนี้ไม่ใช่รายการที่สมบูรณ์และจะได้รับการดูแลตามผลการวิจัยของเราและผลการวิจัยของคุณ คุณสามารถส่งปัญหาของคุณเป็นภาษาไทย พม่า สวาฮิลี ฝรั่งเศส อังกฤษ เยอรมัน ตราดจีน และภาษาจีนแบบง่าย และหากคุณสามารถพูดและเขียนภาษาอื่นที่ไม่ได้อยู่ในรายการนี้ได้ อย่าลังเลที่จะเพิ่มความคิดเห็นของคุณ เนื่องจากเราไม่ต้องการยกเว้นความคิดเห็นที่ผ่านการรับรองเท่านั้น เนื่องจากไม่มีให้บริการในภาษาอังกฤษที่เหมาะสม!

