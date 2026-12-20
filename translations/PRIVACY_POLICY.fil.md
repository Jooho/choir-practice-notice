# Patakaran sa Privacy

Bersyon 11 — may bisa simula 15 Disyembre 2026

> Isinulat ang dokumentong ito ng developer batay sa mga patakarang may bukas na lisensya (openly licensed). Hindi pa ito nasuri ng isang abogado.

> Ang dokumentong ito ay salin ng Patakaran sa Privacy na nakasulat sa Ingles. Ibinigay ang saling ito para matulungan ka; kung may pagkakaiba ang saling ito at ang tekstong Ingles, ang tekstong Ingles ang masusunod.

## 1. Maikling bersyon

Walang account ang ChoirNote at hindi ito nangongolekta ng personal na profile. Nananatili sa device mo ang mga piyesa mo. Ang isang photo, o isang pahina ng PDF, ay lumalabas lang sa device mo para basahin o suriin ng recognition server, na bumubura rito agad kapag nakasagot na ito. Para malaman kung may dalawang awit na magkahalo sa isang photo, ipinapadala ang photo sa server agad pagkatapos mo itong idagdag. Hindi itinatago ang mga photo. Ang developer ang nagpapatakbo ng recognition server. Nagpapakita ang app ng mga patalastas na mula sa Google, at para magawa iyon, nangongolekta ang Google ng ilang impormasyon mula sa device mo (seksyon 7). Kapag nagkaroon ng error ang app, isang maikling error report, na wala ang mga piyesa o photo mo, ang ipinapadala sa developer sa pamamagitan ng Google (seksyon 5). Walang sariling analytics na pinapatakbo ang developer at hindi nito ibinebenta ang data mo.

## 2. Sino ang may pananagutan

Ang ChoirNote ay ginawa at pinapatakbo ng iisang tao, isang indibidwal na developer, hindi ng isang kompanya. Ang developer ang may pananagutan sa data na inilalarawan dito.

Kontak: jay.lee.public@gmail.com

## 3. Ano ang nakatago sa device mo

- Ang mga kantang nagawa mula sa mga photo mo, at ang mga pagwawasto mo.
- Ang mga orihinal na photo, para maikumpara mo ang mga ito habang nagwawasto.
- Ang mga kanta mula sa Library na kinopya mo sa sarili mong mga piyesa, at ang mga binago mo sa mga ito.
- Isang numerong ginawa ng app nang random, na ginagamit ng server para bilangin ang mga photo mo (tingnan ang seksiyon 5).
- Ang mga setting mo (wika, mga kulay, tunog, mga koleksiyon, vibration kapag pumindot, lock ng pag-ikot ng screen).
- Ang mga pinili mo para sa bawat kanta, gaya ng tempo.
- Ang mga sound at video file na pinili mong i-save, sa Download folder ng device mo.
- Ang katotohanan na sumang-ayon ka sa mga tuntunin, pati ang petsa at bersyon nito.

Nananatili ang data na ito sa pribadong storage ng app, maliban sa mga file na sine-save mo sa Download folder. Wala rito ang nakikita ng developer. Hindi ito kinokopya ng app papunta sa developer o sa isang cloud service.

Gumagawa lang ng mga backup file kapag hiniling mo, at napupunta lang ang mga ito kung saan mo ipinadala. Naglalaman ang isang backup file ng mga kanta at photo mo.

## 4. Ano ang ipinapadala sa recognition server, at bakit

Kapag nagdagdag ka ng piyesa, ang bawat photo, o bawat pahina ng PDF na ginawang larawan, ay ipinapadala sa recognition server sa pamamagitan ng naka-encrypt na koneksyon. Ang layunin ay gawin itong mga nota at liriko para sa iyo, at suriin kung may pangalawang awit sa isang photo (tingnan sa ibaba). Pinaliliit muna ang malalaking larawan. Ang larawang maliit na ay ipinapadala nang ganoon na lang, kaya kasama nitong naipapadala ang mga detalyeng itinago ng phone o camera mo sa loob ng file, gaya ng petsa, modelo ng device o, kung itinatala ito ng camera mo, ang lugar; hindi ito binabasa o itinatago ng server.

Para malaman kung may dalawang awit na magkahalo sa isang photo, ipinapadala ang bawat photo sa server agad pagkatapos mo itong idagdag (ilang segundo pagkatapos), bago mo ipabasa ito, at kahit hindi mo na ito ipabasa. Hinahanap lang ng server kung nasaan sa pahina ang mga pamagat ng awit, gaya ng numero ng himno at pamagat, sumasagot, at binubura agad ang photo. Hindi itinatago ang mga photo.

Para sa PDF, ipinapadala rin ang tekstong nakalimbag sa mga pahina nito, gaya ng pamagat, ang liriko at ang mga pangalan ng kompositor at ng sumulat ng liriko, dahil nakatutulong ito sa server na mabasa nang tama ang liriko.

Bukod doon at sa sariling access code ng app, wala nang ibang ipinapadala: walang pangalan, account o contact. Ang server ay:

- nagtatago lang ng photo habang binabasa o sinusuri ito, at pagkatapos ay binubura ito,
- nagbabalik sa app ng mga nakilalang nota at liriko,
- hindi nagtatago ng kopya ng photo o ng resulta,
- hindi gumagamit ng mga photo mo para magsanay ng mga AI system.

Software lang ang bumabasa ng mga photo; walang taong tumitingin sa mga ito.

Karaniwang walang personal na impormasyon sa photo ng sheet music. Pakiusap, huwag magpadala ng mga photo na may makikitang mga tao, o mga pahinang may pribadong sulat-kamay na tala na ayaw mong lumabas sa device mo.

Nakapaloob na sa app ang Library. Walang ipinapadala sa server kapag binubuksan, pinapatugtog, kinokopya o ine-edit ang mga kanta sa Library.

Kapag binuksan ang app, nagbabasa rin ito ng isang maikling pampublikong abiso mula sa GitHub, isang serbisyo na nagho-host ng mga file. Nakalista sa abiso ang mga kanta sa Library na inalis na at ang pinakalumang bersyon ng app na puwede pang gamitin. Walang ipinapadalang anuman tungkol sa iyo o sa mga kanta mo para mabasa ito; gaya ng sa anumang download, nakikita ng GitHub ang IP address ng request.

## 5. Mga teknikal na detalye ng mga request

Gaya ng sa anumang serbisyo sa internet, nakikita ng server at ng network na nasa harap nito ang mga teknikal na detalye ng bawat request, gaya ng oras at IP address. Hindi ito isinusulat ng server. Ang tanging tinatandaan nito, nang mga isang oras at sa working memory nito, ay kung ilang photo ang nanggaling sa isang address, para walang makapag-overload dito. Ang mga talang isinusulat nito para maghanap ng mga sira ay walang address at walang anumang bahagi ng photo mo. Kasama ng bawat photo, nagpapadala rin ang app ng isang numerong ginawa nito nang random sa device mo. Walang sinasabi ang numerong ito tungkol sa iyo o sa device mo. Ginagamit lang ito ng server para bilangin nang hiwalay ang mga photo ng bawat device, para hindi maubos ng mga taong magkakasama sa iisang koneksiyon sa internet ang bahagi ng isa't isa, at kinakalimutan din nito ang numero pagkalipas ng mga isang oras.

Umaabot sa server ang koneksyon sa pamamagitan ng Cloudflare, isang network company na nagpoprotekta sa server laban sa mga atake at overload. Nagtatapos sa Cloudflare ang naka-encrypt na koneksyon mula sa device mo, at ipinapasa ng Cloudflare ang bawat request, kasama ang photo, sa server. Kaya hinahawakan ng mga sistema ng Cloudflare ang photo habang nasa daan ito at nakikita nila ang mga teknikal na detalye ng request. Ginagawa ito ng Cloudflare sa ilalim ng sarili nitong patakaran sa privacy: https://www.cloudflare.com/privacypolicy/

Ginagamit lang ito para mapanatiling gumagana ang serbisyo at para pigilan ang maling paggamit. Hindi ito ginagamit para kilalanin ka, hindi ito pinagsasama sa ibang data, at hindi ito ibinebenta. Ang mga kompanya sa internet na nagdadala ng koneksyon ay maaaring magtago ng sarili nilang mga talaan sa ilalim ng sarili nilang mga patakaran.

### Mga error report

Kapag may nagkaproblema sa app, nagpapadala ito ng maikling error report sa developer sa pamamagitan ng Firebase Crashlytics, isang serbisyo ng Google, para mahanap at maayos ang sira. Sinasabi ng isang report kung ano ang nagkaproblema at kung saan sa sariling code ng app, ang bersyon ng app at ang screen na nakabukas. Sinasabi rin nito ang ilang bagay tungkol sa device: ang modelo nito, bersyon ng system, wika, natitirang memory at storage, at kung paano ito nakapihit. Binibigyan ng Crashlytics ang bawat install ng app ng isang random na numero, para mabilang nang magkakasama ang mga report mula sa iisang phone; hindi ito ang pangalan mo o ang advertising ID mo.

Hindi kailanman naglalaman ang isang report ng mga piyesa, photo, pamagat ng kanta, liriko o pangalan ng file mo, o ng mga sagot ng server. Inaalis ang tekstong sinipi sa isang error message bago ito ipadala.

Ipinapadala lang ang mga report pagkatapos mong pumayag sa mga tuntuning ito. Puwede mong i-off ang mga ito anumang oras sa mga setting ng app, sa ilalim ng Mga error report; buburahin na noon ang mga report na hindi pa naipapadala. Itinatago ng Google ang mga report nang 90 araw at hinahawakan ang mga ito sa ilalim ng sarili nitong patakaran sa privacy: https://policies.google.com/privacy  Paano hinahawakan ng Firebase ang data: https://firebase.google.com/support/privacy

## 6. E-mail na ipinapadala mo

Kung susulat ka sa developer, halimbawa para magtanong o mag-ulat tungkol sa copyright, matatanggap ng developer ang e-mail address mo at anumang isinulat mo. Ginagamit lang ito para sagutin ka at asikasuhin ang kahilingan mo. Itinatago ang mga ulat sa copyright hangga't maaaring kailanganin ang mga ito para ipakita kung ano ang iniulat at kung ano ang ginawa. Binubura ang ibang mga mensahe kapag hindi na kailangan. Puwede mong hilingin na burahin ang mga mensahe mo.

Ang nilalaman ng isang ulat sa copyright ay maaaring ipasa sa pinagmulan ng materyal, gaya ng ipinaliliwanag sa Patakaran sa Copyright. Ipinapasa lang ang contact details mo kung papayag ka.

## 7. Patalastas

Nagpapakita ang app ng mga patalastas na mula sa Google AdMob, isang serbisyo ng Google. Maaaring lumabas ang isang full-screen na patalastas kapag binuksan mo ang app at paminsan-minsan kapag bumalik ka sa listahan mo ng mga piyesa, pero hindi habang nagbabasa ang app ng piyesa at hindi sa screen kung saan mo binabasa at pinapatugtog ang isang piyesa. Kapag gusto mo ng mas maraming libreng pahina, maaari mong piliing panoorin ang isang patalastas hanggang dulo, at kapalit nito ay magbabasa ang app ng mas maraming pahina para sa iyo nang libre at hindi lalabas ang ilang patalastas sa loob ng ilang oras. Binibilang ng app, sa device mo lamang, kung ilang pahina na ang nabasa nito para sa iyo ngayong araw, kung ilan ang babasahin nito nang libre, at kung kailan huling ipinakita ang isang patalastas; hindi ipinapadala kahit saan ang mga bilang na ito. Hindi kailanman ibinibigay sa Google ang mga piyesa, photo at pamagat ng kanta mo.

Para magpakita at magbilang ng mga patalastas, at para pigilan ang pandaraya, maaaring kolektahin ng software ng Google sa loob ng app ang:

- advertising ID ng device mo,
- IP address mo, na mapagkukunan ng tinatayang lokasyon (bansa o lungsod),
- impormasyon tungkol sa device mo, gaya ng modelo, bersyon ng system, wika at laki ng screen,
- kung aling mga patalastas ang ipinakita at kung pinindot mo ang mga ito,
- teknikal na impormasyon tungkol sa takbo ng advertising software, kasama ang mga crash.

Direktang natatanggap ito ng Google; hindi ito nakikita ng developer at mga kabuuan lang ang natatanggap nito, gaya ng kung ilang patalastas ang ipinakita at kung magkano ang kinita ng mga ito. Ginagamit ito ng Google sa ilalim ng sarili nitong patakaran sa privacy: https://policies.google.com/privacy  Paano ginagamit ng Google ang impormasyon mula sa mga app na nagpapakita ng mga patalastas nito: https://policies.google.com/technologies/partner-sites

Ang mga pagpipilian mo:

- Kung saan hinihingi ng batas, itatanong ng app ang pinili mo bago magpakita ng mga patalastas, at puwede mo itong baguhin sa ibang pagkakataon sa mga setting ng app.
- Sa mga setting ng device mo (Google, pagkatapos ay Ads), puwede mong i-reset o burahin ang advertising ID mo. Kung wala ito, hindi nakabatay sa mga interes mo ang mga patalastas.
- Depende sa pinili mo at sa rehiyon mo, maaaring nakabatay ang mga patalastas sa mga interes mo o sa mga pangkalahatang bagay lang, gaya ng app na ginagamit mo at ng tinatayang lokasyon mo.

May mga batas na tinatawag na "pagbebenta" o "pagbabahagi" ang pagpapasa ng data sa isang advertising service. Walang natatanggap na pera ang developer para sa data mo mismo, para lang sa mga patalastas na naipakita. Kung binibigyan ka ng batas na sumasaklaw sa iyo ng karapatang tumanggi sa ganitong pagbabahagi, gamitin ang mga pagpipilian sa itaas o sumulat sa developer.

## 8. Sino pa ang kasangkot

- **Hosting at network.** Tumatakbo ang recognition server sa sariling computer ng developer, hindi sa isang hosting company. Ang mga kompanya sa internet na nagkokonekta rito, kasama ang Cloudflare, ay nagdadala ng mga request at nakikita ang mga teknikal na detalyeng inilarawan sa seksyon 5.
- **E-mail.** Isang Gmail address ang contact address, kaya ang mga mensaheng ipinapadala mo ay hinahawakan ng Google bilang e-mail provider.
- **App store.** Ang store kung saan mo in-install ang app ay nagtatago ng sarili nitong mga talaan tungkol sa mga install at update sa ilalim ng sarili nitong patakaran sa privacy. Maaaring makita ng developer ang mga kabuuan mula sa store, gaya ng bilang ng mga install at mga crash report, pero hindi kung sino ka.
- **Mga awtoridad.** Nagbibigay lang ng impormasyon sa mga awtoridad kung saan hinihingi ito ng batas. Napakakaunti ang hawak ng developer na maaaring ibigay.

- **Patalastas.** Ang Google, gaya ng inilarawan sa seksyon 7.
- **Mga error report.** Ang Google, sa pamamagitan ng Firebase Crashlytics, gaya ng inilarawan sa seksyon 5.
- **Ang abiso.** Ang GitHub, na nagho-host ng maikling pampublikong abiso na inilarawan sa seksyon 4.

Bukod doon, hindi nagbebenta, nagpapaupa o nagbabahagi ng data ang developer sa kahit sino.

## 9. Nasaan ang server

Maaaring nasa ibang bansa ang recognition server kaysa sa bansa mo. Puwede mong tanungin ang developer kung nasaan ito sa kasalukuyan.

Ginagamit ang ChoirNote sa buong mundo. Kapag nagdagdag ka ng piyesa, bumibiyahe ang photo mo papunta sa server para suriin at basahin, at binubura ito roon agad pagkatapos sa bawat pagkakataon. Maaaring iba ang mga patakaran sa proteksyon ng data sa bansa kung nasaan ang server kaysa sa bansa mo. Dahil hindi itinatago ang photo at walang ginagawang personal na profile, naniniwala ang developer na maliit ang panganib. Kung ayaw mong lumabas ng bansa mo ang isang photo, huwag magdagdag ng mga piyesa gamit ang photo; gumagana nang walang server ang Library at ang mga kantang nasa device mo na.

## 10. Ano ang hindi kinokolekta

Hindi hinihingi ng app ang pangalan mo, e-mail address, mga contact o lokasyon. Walang sariling analytics na pinapatakbo ang developer. Ang tanging software mula sa labas na nangongolekta ng impormasyon ay ang advertising software na inilarawan sa seksyon 7 at ang mga error report na inilarawan sa seksyon 5.

## 11. Mga pahintulot at feature ng device

- **Camera at mga photo:** ginagamit ng app ang sariling camera o photo picker ng device mo. Ang natatanggap lang nito ay ang mga larawan ng piyesa na pinili mo.
- **Network:** para maabot ang recognition server, mabasa ang abiso at mag-load ng mga patalastas.
- **Advertising ID:** ginagamit ng advertising software, gaya ng ipinaliliwanag sa seksyon 7.
- **Vibration:** para sa maikling vibration kapag pumindot. Puwede mo itong i-off sa mga setting. Walang data na kinokolekta.
- **Patuloy na paggana sa background:** para hindi maputol ang pagbasa ng mga photo mo kapag umalis ka sa screen. Walang data na kinokolekta.
- **Lock ng pag-ikot ng screen:** pinipigilan ang pag-ikot ng screen habang nag-eensayo ka. Walang data na kinokolekta.

## 12. Mga file na ibinabahagi mo

Lumalabas lang sa app ang mga song file, sound file, video at backup file kapag ini-export o shine-share mo ang mga ito, gamit ang share function ng device mo, papunta sa destinasyong pinili mo. Ang mangyayari sa mga ito roon ay nasa ilalim ng serbisyong iyon at ng taong tumanggap sa mga ito. Ang song file na shine-share mo ay naglalaman lang ng mga nota at liriko; hindi isinasama rito ang mga photo mo. Naglalaman ang isang backup file ng mga kanta mo at mga photo mo.

## 13. Gaano katagal itinatago ang mga bagay

- **Sa device mo:** hanggang burahin mo ang kanta, i-clear ang data ng app o i-uninstall ang app. Nananatili ang mga file sa Download folder at ang mga backup file hanggang ikaw mismo ang magbura sa mga ito.
- **Mga photo sa server:** sa sandali lang na binabasa o sinusuri ang mga ito.
- **Mga teknikal na detalye ng isang request:** mga isang oras, sa working memory lang; tingnan ang seksyon 5.
- **E-mail:** tingnan ang seksyon 6.
- **Mga error report:** itinatago ng Google nang 90 araw; tingnan ang seksyon 5.
- **Impormasyon para sa patalastas:** hawak ng Google sa ilalim ng sarili nitong mga patakaran; tingnan ang seksyon 7.

## 14. Seguridad

- Bumibiyahe ang mga photo sa naka-encrypt na koneksyon papunta sa Cloudflare, na nagpapasa sa mga ito sa server (seksyon 5).
- Walang itinatagong photo o resulta ang server, kaya walang imbakan ng mga piyesa ng mga user na maaaring tumagas.
- Ang data sa device mo ay nasa pribadong storage ng app, na pinoprotektahan ng device mo. Gumamit ng screen lock para protektahan ito.
- Hindi ine-encrypt ng app ang mga backup file at mga na-export na file. Itago ang mga ito sa ligtas na lugar.

Walang sistemang lubos na ligtas. Kung malaman ng developer ang isang problemang nakaaapekto sa data ng mga user, aayusin ito ng developer at sasabihan ang mga user sa angkop na paraan, halimbawa sa app o sa pahina ng source code.

## 15. Ang mga pagpipilian mo at ang mga karapatan mo

Nasa sarili mong mga kamay ang karamihan ng data mo:

- **Tingnan at baguhin:** nasa app ang mga kanta, photo at setting mo, kung saan mo makikita at mae-edit ang mga ito.
- **Dalhin:** gumawa ng backup file o mag-share ng song file.
- **Burahin:** burahin ang isang kanta sa app, o i-uninstall ang app para alisin ang lahat ng nakatago rito.

Para sa kaunting maaaring hawak ng developer (mga e-mail na ipinadala mo, at mga error report), puwede mong hilingin sa developer ang mga sumusunod. Para sa impormasyong hawak ng Google para sa patalastas, gamitin ang mga pagpipilian sa seksyon 7 o ang sariling mga tool ng Google.

- kung ano ang hawak tungkol sa iyo,
- isang kopya nito,
- na iwasto ito,
- na burahin ito,
- na ihinto o limitahan ang paggamit nito.

Sumulat sa jay.lee.public@gmail.com. Sumasagot ang developer sa lalong madaling panahon, karaniwan sa loob ng ilang araw at, anuman ang mangyari, sa loob ng isang buwan. Walang itinatagong talaan ng mga request ang server, kaya karaniwang walang anuman tungkol sa paggamit mo ng app na mahahanap ng developer.

Walang bayad ang paggamit ng mga karapatang ito, at hindi ka tatratuhin nang iba dahil ginamit mo ang mga ito. Depende sa kung saan ka nakatira, maaaring may karapatan ka ring magreklamo sa lokal na awtoridad sa proteksyon ng data.

## 16. Mga bata

Ginawa ang app para sa mga nasa hustong gulang at hindi ito nakatuon sa mga bata. Limitado ang mga patalastas sa nilalamang angkop para sa pangkalahatang manonood. Walang sinumang hinihingan ng personal na data ang developer. Dapat gamitin ng mga bata ang app nang may pagsang-ayon ng magulang o tagapag-alaga, gaya ng sinasabi ng Mga Tuntunin ng Paggamit. Kung naniniwala kang may batang nagpadala ng personal na impormasyon sa developer sa pamamagitan ng e-mail, sumulat sa developer at buburahin ito.

## 17. Mga pagbabago

Maaaring i-update ang patakarang ito. Ang numero ng bersyon at ang petsa sa itaas ang nagpapakita kung aling bersyon ang may bisa. Kung madaragdag ang analytics, mga account, online backup, isang server na nagtatago ng data o ibang advertising service, ia-update ang patakarang ito bago ilabas ang mga bersyong iyon, at muling hihingi ng pagsang-ayon ang app kung mahalaga ang pagbabago.

## 18. Kontak

Mga tanong, kahilingan at reklamo tungkol sa privacy: jay.lee.public@gmail.com

Bahagyang hinango mula sa mga open-source na patakaran ng Basecamp (https://github.com/basecamp/policies) / CC BY 4.0
