# Assamese Tithi Calculator · অসমীয়া তিথি গণনা

**Live site:** `https://bidyutk9.github.io/assamese-tithi-calculator/`

Enter the English date (and time) of a death. The calculator finds the tithi and the Assamese month, then gives the date of the same tithi in the same month for the next five years. It is meant for working out death anniversaries (shraddha).

It works in **English** and **অসমীয়া** (use the buttons at the top of the page).

Created by Bidyut Kalita.

## How to use

1. Enter the date of death. The time is optional; it defaults to 12:00 IST.
2. Choose the year to start from (it defaults to next year).
3. Choose a month system:
   - **Lunar, purnimanta**: the month ends on the full moon (default).
   - **Lunar, amanta**: the month ends on the new moon.
   - **Assamese solar month**: Bohag to Choit, by the Sun's position.
4. Read the dates.

For 6 December 2012 the result is Krishna Ashtami in Aghon, and the next date is 21 November 2027.

## Calculation methods

- **Borkotoki style (default):** a traditional Surya Siddhanta calculation, like printed Assamese panjikas. Its Moon-apogee phase and clock shift were fitted to the tithi times in the Borkotoki Dewal Panjika for Xaon 1426 (July–August 2019). It then matched 8 other days of that page, which were not used in the fit, to within 4–7 minutes. It has been checked against that one printed month only.
- **Modern astronomical (Drik style):** matches Drik Panchang to within about 5 minutes. It can differ from a printed panjika by several hours at some tithi boundaries.

Near an adhik (extra) month the two methods can disagree on the month, so check those years against your panjika.

## How it works

- The Sun's and Moon's positions are calculated with standard astronomical formulas (Meeus), using the Lahiri ayanamsa and Indian Standard Time.
- A tithi is each 12° of the Moon's lead over the Sun. The month comes from the new moons and the Sun's position.
- For each year, every day is checked for the same tithi in the same month, at about 2 PM (aparahna). If the tithi is not present then, other times of day are tried and the result is marked.
- If the tithi covers the afternoon on two days in a row, both dates are shown.
- Adhik months are skipped in favour of the nija month.

Everything runs in the browser, with no server and no tracking. The whole app is `index.html`.

## Accuracy

I checked the tithi start and end times against Drik Panchang for 2027–2029 (all within 5 minutes) and ten 2025 festival tithis (all matched). Even so:

- A date can differ by one day from a printed Assamese panjika when a tithi starts or ends close to the afternoon cut-off.
- Kshaya months (a lunar month that is skipped) are not handled.
- Festival dates follow extra rules (for example night-time tithi), so they are not the same as shraddha dates.

For the ceremony itself, always confirm the day with your family priest or panjika.

## Run it

Open `index.html` in a browser. To publish: Settings → Pages → deploy from the `main` branch, `/ (root)`.

## Licence

MIT. See `LICENSE`.

---

## অসমীয়াত

মৃত্যুৰ ইংৰাজী তাৰিখ (আৰু সময়) দিলে এই গণনাযন্ত্ৰই তিথি আৰু অসমীয়া মাহ উলিয়াই আগন্তুক পাঁচ বছৰত একে মাহৰ একে তিথিৰ তাৰিখ দেখুৱায়। মৃত্যুৰ বাৰ্ষিকী (শ্ৰাদ্ধ) নিৰ্ণয়ৰ বাবে ইয়াক বনোৱা হৈছে।

নিৰ্মাতা: বিদ্যুৎ কলিতা।

### ব্যৱহাৰ

1. মৃত্যুৰ তাৰিখ দিয়ক। সময় দিলেও হয়; নিদিলে IST দুপৰীয়া ১২:০০ ধৰা হয়।
2. কোন বছৰৰ পৰা দেখিব লাগে বাছক (নিদিলে আগন্তুক বছৰ)।
3. মাহৰ ব্যৱস্থা বাছক: পূৰ্ণিমান্ত (পূৰ্ণিমাত মাহ শেষ), অমান্ত (অমাৱস্যাত মাহ শেষ), বা অসমীয়া সৌৰ মাহ (বহাগৰ পৰা চ’তলৈ)।
4. তাৰিখবোৰ চাওক।

### সঠিকতা

তিথিৰ আৰম্ভ আৰু শেষৰ সময় Drik Panchang ৰ লগত মিলাই চোৱা হৈছে (২০২৭–২০২৯ত ৫ মিনিটৰ ভিতৰত)। তথাপি তিথি আপৰাহ্ণৰ সীমাৰ ওচৰত আৰম্ভ বা শেষ হ’লে ছপা অসমীয়া পঞ্জিকাৰ লগত এদিনৰ পাৰ্থক্য হ’ব পাৰে। শ্ৰাদ্ধৰ দিন নিশ্চিত কৰিবলৈ নিজৰ পুৰোহিত বা পঞ্জিকাৰ পৰামৰ্শ লওক।
