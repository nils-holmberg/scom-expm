# Random assignment for online survey experiments

*Cognitive Communication Effects in the Social Sciences (CCESS)*  
Nils Holmberg

[![Code licensed under MIT](https://img.shields.io/badge/Code-MIT-blue.svg)](license.md#mit-license)
[![Documentation licensed under CC BY 4.0][cc-by-shield]][cc-by]

**Using this app in research?** You can use and adapt it freely. Please [cite Holmberg (2026)](#cite-the-software) in any publication that reports a study using the app or a modified version.

Share one link with all participants. When someone opens it, [`index.html`](index.html) runs JavaScript in their browser, chooses a condition at random and redirects them to the corresponding questionnaire. You can use Google Forms or any survey platform that gives you a separate respondent link for each condition.

Each condition has the same chance of selection on every visit. With two conditions, for example, each has a 50% chance. Group sizes can differ, and reopening the link can assign the same person to a different condition. The app does not store assignments. Make sure your survey responses identify the condition, for example by collecting responses in separate forms.

## Set up your experiment

Watch Nils Holmberg’s [Create an online survey experiment using Netlify](https://www.youtube.com/watch?v=RpEeZiV8jGY) for a walkthrough.

1. Prepare one questionnaire per condition. Copy the link that respondents use to answer each questionnaire. Keep editing links private.
2. On GitHub, select **Download raw file** for both [`index.html`](index.html) and [`license.md`](license.md). Save them together in a new folder so the MIT notice accompanies the app. Open `index.html` in a plain-text editor.
3. Set `n_conditions` to the number of conditions in your study. The default is two.
4. In `switch (condition)`, replace the existing URLs with your respondent links. Keep the quotation marks and the `break` after each case. Save the file.

For two conditions, the setting and the first two cases should look like the examples below. Replace both example URLs before testing. Edit these sections in place so the randomization and redirect code stays intact.

```javascript
const n_conditions = 2;
```

```javascript
case 1:
  targetURL = "https://example.org/control";
  break;

case 2:
  targetURL = "https://example.org/treatment";
  break;
```

For three or four conditions, replace the placeholder URLs in the additional cases. For more than four, add numbered cases before `default`. Check that every number from 1 through `n_conditions` has a working destination. Anyone who can view the page source can see the URLs.

## Publish on Netlify

1. Sign in to Netlify and open [Netlify Drop](https://app.netlify.com/drop).
2. Drag the folder containing your edited `index.html` and `license.md` onto the page. Put both files directly inside the folder. The app needs no build command or additional software.
3. Open the published site URL in a private browser window to test access as a participant. Reopen the site URL until you have seen each condition. Check that the questionnaires accept responses and that you can tell which condition each test response came from.
4. Share the **Netlify site URL** with participants. Copy it from Netlify because the address bar shows a questionnaire URL after the redirect.

To update the same site, save your changes locally, open the project’s **Deploys** page and drag the updated folder into the upload area at the bottom. Test the site again. See [Netlify’s drag-and-drop instructions](https://docs.netlify.com/deploy/create-deploys/#drag-and-drop).

## Cite the software

Please cite the software in your methods section and include the reference below in your reference list. This helps readers identify the randomization procedure and gives credit to the author. The reference links to the code from 23 February 2026.

**Using the original code**

> We randomly assigned participants to experimental conditions using Holmberg’s (2026) web application.

**Using modified code**

> We adapted Holmberg’s (2026) web application to assign participants to three conditions with equal probability.

Describe the changes you actually made and how they affected assignment. If you publish your adaptation, also link to the version you used.

### APA 7

Holmberg, N. (2026). *Random assignment for online survey experiments: Cognitive Communication Effects in the Social Sciences (CCESS)* [Computer software]. GitHub. <https://github.com/nils-holmberg/scom-expm/tree/dd25e11e65d6351ffc65beb0ed1ddc2071ad43b3/web/forms>

```text
Holmberg, N. (2026). Random assignment for online survey experiments: Cognitive Communication Effects in the Social Sciences (CCESS) [Computer software]. GitHub. https://github.com/nils-holmberg/scom-expm/tree/dd25e11e65d6351ffc65beb0ed1ddc2071ad43b3/web/forms
```

### BibTeX

```bibtex
@misc{holmberg2026random,
  author       = {Holmberg, Nils},
  title        = {Random assignment for online survey experiments: {Cognitive Communication Effects in the Social Sciences (CCESS)}},
  year         = {2026},
  howpublished = {GitHub},
  note         = {Computer software},
  url          = {https://github.com/nils-holmberg/scom-expm/tree/dd25e11e65d6351ffc65beb0ed1ddc2071ad43b3/web/forms}
}
```

## License and attribution

**Software.** The [MIT License](license.md#mit-license) covers `index.html` and the code examples in this README. You may use, modify and distribute the code, including commercially. Include Nils Holmberg’s copyright notice and the MIT permission notice in all copies or substantial portions of the software. Keeping `license.md` with the app is a simple way to do this.

**Research credit.** Nils Holmberg asks researchers to [cite the software](#cite-the-software) when reporting their findings. Citation is voluntary under the MIT License.

**Documentation.** Nils Holmberg licenses the prose in this README under [Creative Commons Attribution 4.0 International (CC BY 4.0)][cc-by]. When sharing or adapting the text, credit Nils Holmberg, link to the [original README](https://github.com/nils-holmberg/scom-expm/tree/main/web/forms#readme) and the [license][cc-by], and indicate any changes.

## Further reading

[The practice of experiments](https://nils-holmberg.github.io/ccess/web/expm-mcom/02-00-Part-II.html) introduces Part II of *Experiments* by Nils Gustafsson and Nils Holmberg. It follows a communication research example from study design to implementation.

[cc-by]: https://creativecommons.org/licenses/by/4.0/
[cc-by-shield]: https://img.shields.io/badge/Documentation-CC%20BY%204.0-lightgrey.svg
