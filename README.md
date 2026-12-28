# Unfiltered Storytelling

A phone first learning experience that goes with a live talk. People in the room scan a QR code, answer three honest questions on their own phone, and leave with their answers and a place to get help.

**Student page:** [unfilteredstorytelling.com](https://unfilteredstorytelling.com)

**Faculty and staff page:** [unfilteredstorytelling.com/faculty](https://unfilteredstorytelling.com/faculty)

## What it is

Unfiltered Storytelling is a speaking series by Dacari Middlebrooks. This site is the companion to two talks given at Southern University in Baton Rouge, Louisiana, in November 2026. A talk ends when the room empties. The page is the part people keep.

## Who it is for

**Students.** The home page goes with "A Greek Pool Party, Cascade Skating Rink, and a Detour Sign That Stopped It All." It walks through the Unmet Expectations Model from Dacari's book, *The Depressed Millennial: Surviving Unmet Expectations*. The model is a loop of four stages: Expectation, Filter, Detour, and Work. Then it asks for three answers: my sip, my rink, and my sign.

**Faculty and staff.** The faculty page goes with "50,000 Hours and the Math Nobody Does." Forty hours a week, fifty weeks a year, for twenty five years, comes to 50,000 hours. It asks what I came here for, where my hours actually go, and one thing I'll set down this semester.

Both pages carry crisis and counseling resources, including 988, along with campus support for the people each page serves.

## How it works

Answers save in the visitor's own browser using `localStorage`. The site has no accounts, no database, no form submissions, and no analytics code, so the answers are never sent to the site owner. Two buttons open the visitor's own email or text app with the answers filled in, and nothing goes out until they press send.

Answers stay on that device and in that browser. Clearing browser data erases them, and anyone sharing the device can see them.

## How it was built

The site is plain HTML, CSS, and JavaScript. Each page is one self contained file, with no framework, no packages, and no build step. The model diagram is inline SVG. The design is navy, light blue, and cream, laid out for a phone, and it follows the visitor's light or dark setting.

The typefaces are Playfair Display and Inter, loaded from Google Fonts. That's the only outside service the pages call when they load.

Dacari Middlebrooks created the talks, the model, and the stories. The pages were built in collaboration with Claude, Anthropic's AI assistant. The site is hosted on Netlify.

## Project files

```
unfiltered-storytelling/
├── index.html            Student page
├── faculty/
│   └── index.html        Faculty and staff page
├── README.md
└── .gitignore
```

## Run it on your computer

Open `index.html` in a browser. To make the `/faculty` address work the way it does live, run this from the project folder and visit `http://localhost:8000`:

```
python3 -m http.server 8000
```

## Put it online

Any static host will work. On Netlify, drag the project folder onto the deploy box, or connect the repository with the build command left blank and the publish directory set to the project root. The site needs no environment variables or API keys.

Before using it for another campus, replace the Southern University counseling information on both pages and confirm every phone number.

## Contact

Dacari Middlebrooks, Undecided Major, LLC, Atlanta, Georgia

[Substack](https://dacarij.substack.com) · [LinkedIn](https://www.linkedin.com/in/dacarimiddlebrooks) · [Instagram](https://www.instagram.com/dacarij)
