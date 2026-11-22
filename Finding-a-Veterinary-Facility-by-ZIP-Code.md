**Authors:** Siam Siam

> **Under development:** The ZIP code search is not available yet. The search logic is built, but the homepage search box is still disabled and shows **"Search availability coming soon."** This page describes how the search will work once it is connected. Sections marked **(Planned)** will be updated when the feature is finished.

The ZIP code search helps pet owners in an emergency find the closest veterinary emergency room (ER). Enter a ZIP code, and Take the Lead will show nearby facilities with their contact information, hours, and distance.

Members and Guests can both use the search. You do not need an account or need to log in.

> **In an emergency:** This is not veterinary advice. In an emergency, call your nearest ER vet.

---

## Coverage Area

The search covers **109 ZIP codes in the Hampton Roads area of Virginia**. ZIP codes outside this area are not supported yet.

---

## Step 1: Find the Emergency Search Box

Go to the Take the Lead **Home** page. Scroll to the box titled **"Experiencing an Emergency? Let us Help."**

The search is on the Home page only. The site header has links to **Home**, **Dashboard**, and **Get Help**, but none of them opens the search. **Get Help** goes to the Contact Us page.

The box displays this notice:

> "Input your zipcode so we can match you to the closest emergency care specialist in your area (information is subject to change and may not be correct at the time of search; please call before driving to a location)."

_**Current status:** The ZIP code field and **Search** button are disabled and show "Search availability coming soon."_

<img src="images/10-finding-vet-by-zip/01-emergency-search-box.png" alt="Experiencing an Emergency? Let us Help search box on the Home page" width="660" />

---

## Step 2: Enter Your ZIP Code (Planned)

Type your 5-digit ZIP code into the ZIP code field, then select **Search**.

Take the Lead checks the ZIP code before searching:

| What You Enter | What Happens |
|---|---|
| A 5-digit ZIP code in the Hampton Roads area (for example, `23529`) | The search runs and shows results. |
| Fewer or more than 5 digits, or letters (for example, `2351` or `abcde`) | The ZIP code is rejected as invalid. |
| A valid ZIP code outside the coverage area (for example, `90210`) | The ZIP code is marked as outside the coverage area. |

_**Planned wording:** The on-screen error messages have not been written yet. The proposed messages are "Please enter a 5 digit ZIP code." and "We only cover the Hampton Roads area right now."_

---

## Step 3: Review the Results (Planned)

The search finds the closest emergency facilities to your ZIP code:

- **The nearest ER**
- **The nearest 24/7 hospital,** shown only if the nearest ER is not open 24 hours a day
- **The 3 nearest general hospitals**

_**Note:** The Home page box is designed for emergency care, so it will likely show only the ER results when it is finished. This page will be updated to match._

Each result includes:

| Detail | Description |
|---|---|
| Name | The facility's name |
| Address | The facility's street address |
| Phone number | The number to call before you go |
| Website | A link to the facility's website |
| ER | Whether the facility is an emergency room |
| Open 24/7 | Whether the facility is open 24 hours a day, 7 days a week |
| Emergency hours | The hours the facility accepts emergencies |
| Price level | Low, moderate, or high |
| Distance | How far the facility is from your ZIP code, in miles |

---

## Step 4: Call Before You Go

Call the facility before you drive there. Hours, services, and availability can change, and the information shown may not be correct at the time of your search.

---

## Troubleshooting (Planned)

| Problem | What to Do |
|---|---|
| The ZIP code is rejected as invalid | Enter exactly 5 digits with no spaces or letters. |
| The ZIP code is outside the coverage area | The search only covers Hampton Roads right now. Search online for an emergency veterinarian near you, or call your regular veterinarian. |
| A phone number or address is wrong | Check the facility's website, then call to confirm. |

---

## Related Pages

- [[Using the AI Chatbot]] – The Care Guidance chatbot can also point you to emergency care when your pet has serious symptoms.
- [[Browsing Educational Resources]]
- [[Home]]