# Responsive Product Pricing Cards

**InternCircle · Fullstack Web Development · Project 03**

Paceboard is a fictional project-management product. This demo compares Starter, Pro and Team with a Monthly/Yearly switch and five features per plan. Pro is highlighted because it includes unlimited projects and collaboration for a small team. Team offers the lowest cost per included collaborator.

## Open the demo

Extract the ZIP and open `index.html` in a browser. You can also open the extracted folder in VS Code and run `index.html` with the Live Server extension. The demo uses HTML, CSS and JavaScript and runs without installing packages.

| Plan | Monthly | 12 monthly payments | Yearly | Savings |
| --- | ---: | ---: | ---: | ---: |
| Starter | $15 | $180 | $144 | 20% |
| Pro | $30 | $360 | $288 | 20% |
| Team | $60 | $720 | $576 | 20% |

Select **Yearly** to see the annual total and **per year** label on every card. Choose a plan to open its demo summary at the currently displayed price. Use **Back to plans** or Escape to close the summary.

## Files

| File | Contents |
| --- | --- |
| `index.html` | Pricing section, plan features and prices stored in data attributes |
| `style.css` | Responsive CSS Grid, badge ribbons, hover movement and keyboard focus |
| `app.js` | Billing switch, screen-reader status, card order and demo selections |
| `Pricing_Monthly.png` | Monthly screenshot |
| `Pricing_Yearly.png` | Yearly screenshot |
| `Pricing_Mobile.png` | Mobile screenshot at 360 px |
| `Project_03_Report.pdf` | Project summary, verification and submission screenshots |

The desktop grid uses three columns. Below 800 px the cards stack and Pro moves first in both visual and keyboard order. The hover lift is enabled when the pointer supports hover and the user has allowed motion. [CSS Grid](https://developer.mozilla.org/en-US/docs/Web/CSS/Guides/Grid_layout) · [CSS transitions](https://developer.mozilla.org/en-US/docs/Web/CSS/Guides/Transitions/Using)

## Publish and submit

1. Extract the ZIP and upload its contents to a GitHub repository. Keep `index.html`, `style.css` and `app.js` together at the repository root.
2. Open **Settings → Pages**. Under **Build and deployment**, choose **Deploy from a branch**, select the branch containing the files, select **/(root)** and save. [GitHub Pages guide](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)
3. Open the published page and check the billing switch on your phone. Submit the live page URL, the GitHub repository URL and the monthly and yearly screenshots from this package.
