# Customer Persona Maker

A one-page web tool that turns a short form about a customer into a clean, printable customer persona card.

## Who it is for

Small business owners and marketing students who need a persona fast.

This is my final project for MKT 7910.

## Why I built it

In marketing, every campaign starts with knowing the customer, and making personas by hand takes a long time.

## How to run it

1. Download the project: click the green **Code** button, then **Download ZIP**.
2. Unzip the ZIP file.
3. Double-click `index.html`.

It opens in your web browser, for example Chrome. No internet needed.

## How to use it

1. **Fill in the form** on the left:
   - Name, Age, Job, City
   - Short bio
   - Goals, Problems (pain points), What makes them buy: write one per line.
   - Favorite channels: tick the boxes (Instagram, Facebook, YouTube, Google, WhatsApp, Email).
     For other channels, type them in the "Other channels" box, with commas between them.
   - Quote
   - How we can help (the marketing message for this person)

   Or click **Fill example**. It fills the form with an example customer of an Indian sweets shop:
   Priya Sharma, a school teacher in Dayton, Ohio.
2. **Click "Make Persona".** The persona card shows on the right.
   - The card needs a name. Without a name, the tool says "Please add a name first."
   - Empty fields do not show on the card.
3. **Click "Print / Save as PDF".** The print window opens.
   To save a PDF, choose "Save as PDF". Only the card prints, on 1 page.

### The persona card

- **Left (dark navy sidebar):** the first letters of the name, the name, age, job, city, and favorite channels.
- **Right:** the quote, About (the bio), Goals, Problems, What makes them buy, and "How we can help".

## What does not work yet

- Nothing is saved. If you close or refresh the page, the persona is gone.
  Print it or save it as a PDF first.
- You can make only one persona at a time.

## How I built it with Claude Code

### My rules (in CLAUDE.md)

- Keep everything in one file: `index.html`.
- No outside libraries, fonts or pictures from the internet. It must work offline in class.
- No login, no database, no server. It only opens in a browser.
- Do not save or send anything people type. Nothing leaves the page.
- Use simple English on the page. Clean, friendly design.
- Always make a plan first and wait for my "yes" before building.
- Never delete a file without asking me.

### Version 1

- I used Plan mode first. Claude made a plan, and I read it.
- I changed the plan: the example customer was from Pune. I changed her to an Indian woman in Dayton, Ohio,
  who misses sweets from home. I changed it to Dayton, Ohio because my target customers are Indian families in the US.
- Then I accepted the plan, and Claude built the tool.
- What did not work: print preview did not show inside the Claude app.
  I tested printing in Chrome instead, and it worked.
- What I checked by hand:
  - Every field on the card matches the form (3 goals, 3 problems, 4 reasons to buy, 3 channels).
  - Empty name: the tool says "Please add a name first."
  - Very long name: it moves to 2 lines and stays inside the card.
  - Print in Chrome: only the card prints, on 1 page.

### Version 2 (design)

- I asked for 2 card designs with a switch button: Design A (orange) and Design B (a new modern design
  with a different color and layout).
- Design B had a dark teal sidebar on the left and boxes on the right.
- I chose Design B because it looks professional, like personas that real companies use.
- What I asked Claude to change:
  - Remove Design A and the switch button.
  - The favorite channels were on the right side. Move them into the sidebar.
  - Change the colors from dark teal to blue and white. Then the blue was too bright for me,
    so I asked for dark navy blue.
- Claude checked my build log and told me some lines did not match what really happened.
  I fixed the log so it is true.
- What I checked by hand:
  - The favorite channels are in the sidebar now.
  - In Chrome, Fill example and Make Persona work, and Print still fits on 1 page.

More details are in `BUILD-LOG.md`.

## Files

- `index.html`: the whole tool (HTML, CSS and JavaScript in one file)
- `README.md`: this file. What the tool is and how to run it.
- `CLAUDE.md`: my project rules for Claude Code
- `BUILD-LOG.md`: my notes for each version: what I asked, what I changed, and what I checked
- `.gitattributes`: a small settings file for Git (how it saves line endings in text files)
