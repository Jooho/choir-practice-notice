# Privacy Policy

Version 11 — effective 15 December 2026

> This document was written by the developer with reference to openly licensed policies. It has not been reviewed by a lawyer.

> The app also shows this policy in its other languages. Those translations are there to help you; if a translation differs from this English text, the English text applies.

## 1. Short version

ChoirNote has no accounts and collects no personal profile. Your scores stay on your device. A photo, or a page of a PDF, leaves your device only to be read or checked by the recognition server, which deletes it as soon as it has answered. To check whether two songs are mixed in one photo, the photo is sent to the server right after you add it. Photos are not stored. The recognition server is run by the developer. The app shows advertising supplied by Google, and Google collects some information from your device to do that (section 7). If the app runs into an error, a short error report, without your scores or photos, is sent to the developer through Google (section 5). The developer runs no analytics of its own and does not sell your data.

## 2. Who is responsible

ChoirNote is made and run by one person, an individual developer, not a company. The developer is responsible for the data described here.

Contact: jay.lee.public@gmail.com

## 3. What is stored on your device

- The songs produced from your photos, and your corrections.
- The original photos, so you can compare them while correcting.
- Library songs you copied into your own scores, and your changes to them.
- A number the app made up at random, by which the server counts your photos (see section 5).
- Your settings (language, colours, sound, collections, touch buzz, screen rotation lock).
- Your choices for each song, such as tempo.
- Sound and video files you choose to save, in your device's Download folder.
- The fact, date and version of your agreement to the terms.

This data stays in the app's private storage, except the files you save to the Download folder. The developer cannot see any of it. It is not copied to the developer or to a cloud service by the app.

Backup files are created only when you ask for one and go only where you send them. A backup file contains your songs and photos.

## 4. What is sent to the recognition server, and why

When you add a score, each photo, or each page of a PDF turned into a picture, is sent over an encrypted connection to the recognition server. The purpose is to turn it into notes and words for you, and to check a photo for a second song (below). Large pictures are reduced in size first. A picture that is already small is sent as it is, so details your phone or camera stored inside the file, such as the date, the device model or, if your camera records it, the place, go with it; the server does not read or keep them.

To check whether two songs are mixed in one photo, each photo is sent to the server right after you add it (a few seconds later), before you ask for it to be read, and even if you then do not. The server only looks for where song headings, such as a hymn number and a title, stand on the page, answers, and deletes the photo at once. Photos are not stored.

For a PDF, the text printed on its pages, such as the title, the words and the names of the composer and writer, is also sent, because it helps the server read the words correctly.

Apart from that and the app's own access code, nothing is sent: no name, account or contact. The server:

- keeps the photo only while it is being read or checked, then deletes it,
- returns the recognised notes and lyrics to the app,
- keeps no copy of the photo or the result,
- does not use your photos to train AI systems.

Photos are read by software only; nobody looks at them.

A photo of sheet music normally contains no personal information. Please do not send photos that show people, or pages with private handwritten notes you would not want to leave your device.

The Library is packed inside the app. Opening, playing, copying or editing Library songs sends nothing to the server.

When it is opened, the app also reads a short public notice from GitHub, a file-hosting service. The notice lists Library songs that have been taken out and the oldest version of the app that may still be used. Nothing about you or your songs is sent to read it; as with any download, GitHub sees the IP address of the request.

## 5. Technical details of requests

As with any internet service, the server and the network in front of it see the technical details of each request, such as the time and the IP address. The server does not write these down. It only remembers, for about one hour and in its working memory, how many photos came from an address, so that nobody can overload it. The notes it writes for finding faults contain no address and no part of your photo. With each photo the app also sends a number that it made up at random on your device. The number says nothing about you or your device. The server uses it only to count the photos of each device separately, so that people who share one internet connection do not use up each other's share, and it forgets the number after about one hour as well.

The connection reaches the server through Cloudflare, a network company that protects the server from attacks and overload. The encrypted connection from your device ends at Cloudflare, which passes each request, photo included, on to the server. Cloudflare's systems therefore handle the photo while it is on its way and see the technical details of the request. Cloudflare does this under its own privacy policy: https://www.cloudflare.com/privacypolicy/

This is used only to keep the service running and to stop misuse. It is not used to identify you, is not combined with other data, and is not sold. The internet companies that carry the connection may keep their own records under their own rules.

### Error reports

If something goes wrong in the app, it sends a short error report to the developer through Firebase Crashlytics, a Google service, so that the fault can be found and fixed. A report says what went wrong and where in the app's own code, the app version and the screen that was open. It also says some things about the device: its model, system version, language, free memory and storage, and which way it was turned. Crashlytics gives each installation of the app a random number, so that reports from the same phone can be counted together; it is not your name or your advertising ID.

A report never contains your scores, photos, song titles, words, file names or the server's answers. Text quoted in an error message is taken out before it is sent.

Reports are sent only after you have agreed to these terms. You can turn them off at any time in the app's settings, under Error reports; reports not yet sent are then deleted. Google keeps the reports for 90 days and handles them under its own privacy policy: https://policies.google.com/privacy  How Firebase handles data: https://firebase.google.com/support/privacy

## 6. E-mail you send

If you write to the developer, for example with a question or a copyright report, the developer receives your e-mail address and whatever you write. This is used only to answer you and to handle your request. Copyright reports are kept as long as they may be needed to show what was reported and what was done. Other messages are deleted when they are no longer needed. You can ask for your messages to be deleted.

The substance of a copyright report may be passed to the source of the material, as the Copyright Policy explains. Your contact details are passed on only if you agree.

## 7. Advertising

The app shows advertisements supplied by Google AdMob, a service of Google. A full-screen advertisement may appear when you open the app and now and then when you come back to your list of scores, not while the app reads a score and not on the screen where you read and play a score. When you want more free pages, you may choose to watch one advertisement to its end; the app then reads more pages for you free and some advertisements do not appear for some hours. The app counts on your device alone how many pages it has read for you today, how many it will read free, and when an advertisement was last shown; these counts are not sent anywhere. Your scores, photos and song titles are never given to Google.

To show and count advertisements, and to prevent fraud, Google's software inside the app may collect:

- your device's advertising ID,
- your IP address, from which a rough location (country or city) can be worked out,
- information about your device, such as model, system version, language and screen size,
- which advertisements were shown and whether you touched them,
- technical information about how the advertising software runs, including crashes.

Google receives this directly; the developer does not see it and only receives totals, such as how many advertisements were shown and what they earned. Google uses it under its own privacy policy: https://policies.google.com/privacy  How Google uses information from apps that show its advertisements: https://policies.google.com/technologies/partner-sites

Your choices:

- Where the law requires it, the app asks for your choice before advertisements are shown, and you can change it later in the app's settings.
- In your device's settings (Google, then Ads) you can reset or delete your advertising ID. Without it, advertisements are not based on your interests.
- Depending on your choice and your region, advertisements may be based on your interests or only on general things such as the app you are using and your rough location.

Some laws call passing data to an advertising service "selling" or "sharing". The developer receives no money for your data as such, only for advertisements shown. If your law gives you the right to refuse such sharing, use the choices above or write to the developer.

## 8. Who else is involved

- **Hosting and network.** The recognition server runs on the developer's own computer, not at a hosting company. The internet companies that connect it, Cloudflare among them, carry the requests and see the technical details described in section 5.
- **E-mail.** The contact address is a Gmail address, so messages you send are handled by Google as the e-mail provider.
- **App store.** The store you installed the app from keeps its own records about installs and updates under its own privacy policy. The developer may see totals from the store, such as the number of installs and crash reports, but not who you are.
- **Authorities.** Information is given to authorities only where the law requires it. The developer holds very little that could be given.

- **Advertising.** Google, as described in section 7.
- **Error reports.** Google, through Firebase Crashlytics, as described in section 5.
- **The notice.** GitHub, which hosts the short public notice described in section 4.

Apart from that, the developer does not sell, rent or share data with anyone.

## 9. Where the server is

The recognition server may be in a different country from yours. You can ask the developer where it currently is.

ChoirNote is used around the world. When you add a score, your photo travels to the server to be checked and read, and is deleted there right after each time. The country where the server is may have different data protection rules from yours. Because the photo is not kept and no personal profile is made, the developer believes the risk is small. If you do not want a photo to leave your country, do not add scores by photo; the Library and songs already on your device work without the server.

## 10. What is not collected

The app does not ask for your name, e-mail address, contacts or location. The developer runs no analytics of its own. The only outside software that collects information is the advertising software described in section 7 and the error reports described in section 5.

## 11. Permissions and device features

- **Camera and photos:** the app uses your device's own camera or picture chooser. It receives only the pictures of a score that you choose.
- **Network:** to reach the recognition server, to read the notice and to load advertisements.
- **Advertising ID:** used by the advertising software, as section 7 explains.
- **Vibration:** for the short touch buzz. You can turn it off in the settings. No data is collected.
- **Keep working in the background:** so that reading your photos is not cut off when you leave the screen. No data is collected.
- **Screen rotation lock:** keeps the screen from turning while you practise. No data is collected.

## 12. Files you share

Song files, sound files, videos and backup files leave the app only when you export or share them, through your device's share function, to the destination you pick. What happens to them there is governed by that service and by the person who receives them. A song file you share contains the notes and words only; your photos are not put in it. A backup file contains your songs and your photos.

## 13. How long things are kept

- **On your device:** until you delete the song, clear the app's data or uninstall the app. Files in the Download folder and backup files stay until you delete them yourself.
- **Photos on the server:** only for the moment they are being read or checked.
- **Technical details of a request:** about one hour, in working memory only; see section 5.
- **E-mail:** see section 6.
- **Error reports:** kept by Google for 90 days; see section 5.
- **Advertising information:** held by Google under its own rules; see section 7.

## 14. Security

- Photos travel over an encrypted connection to Cloudflare, which passes them on to the server (section 5).
- The server keeps no photos or results, so there is no store of users' scores that could leak.
- Data on your device is in the app's private storage, protected by your device. Use a screen lock to protect it.
- Backup files and exported files are not encrypted by the app. Keep them somewhere safe.

No system is perfectly secure. If the developer learns of a problem that affects users' data, the developer will fix it and tell users in a suitable way, for example in the app or on the source code page.

## 15. Your choices and your rights

Most of your data is in your own hands:

- **See and change:** your songs, photos and settings are in the app, where you can view and edit them.
- **Take with you:** make a backup file or share a song file.
- **Delete:** delete a song in the app, or uninstall the app to remove everything stored inside it.

For the little the developer may hold (e-mails you sent, and error reports), you can ask the developer the following. For information held by Google for advertising, use the choices in section 7 or Google's own tools.

- what is held about you,
- for a copy of it,
- to correct it,
- to delete it,
- to stop or limit its use.

Write to jay.lee.public@gmail.com. The developer answers as soon as possible, usually within a few days and in any case within a month. The server keeps no record of requests, so there is normally nothing about your use of the app that the developer could look up.

Using these rights costs nothing, and you will not be treated differently for using them. Depending on where you live, you may also have the right to complain to your local data protection authority.

## 16. Children

The app is made for adults and is not directed at children. Advertising is limited to content suitable for general audiences. The developer asks no one for personal data. Children should use the app with the agreement of a parent or guardian, as the Terms of Use say. If you believe a child has sent personal information to the developer by e-mail, write to the developer and it will be deleted.

## 17. Changes

This policy may be updated. The version number and date at the top show which version applies. If analytics, accounts, online backup, a server that keeps data or another advertising service are added, this policy will be updated before those versions are released, and the app will ask for agreement again where the change is important.

## 18. Contact

Questions, requests and complaints about privacy: jay.lee.public@gmail.com

Adapted in part from the Basecamp open-source policies (https://github.com/basecamp/policies) / CC BY 4.0
