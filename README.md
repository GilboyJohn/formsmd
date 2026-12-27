<h1 align="center">Forms.md</h1>

<p align="center"><strong>Build a multi-step form that changes with each answer.</strong></p>
<p align="center"><a href="https://github.com/formsmd/formsmd">Upstream project</a> · <a href="#installation">Install</a> · <a href="#usage">Try the example</a> · <a href="CONTRIBUTING.md">Contribute</a> · <a href="LICENSE">License</a></p>

<p align="center"><a href="#usage"><img src="docs/assets/readme/conditional-question.png" width="1000" alt="The display condition for positionOther sits beside the running form. Selecting Other reveals a text field filled with Sound designer."></a><br><sub>Select Other to enter a custom position. Switch to Founder and the follow-up field disappears.</sub></p>

This fork follows [Forms.md](https://forms.md), formerly Blocks.md. Use [the documentation](https://docs.forms.md) for more form controls and examples.

## Installation

### Install via npm

```
npm install formsmd
```

### Use in browser

Download the distribution files from this repo and include them using `<link>` and `<script>` tags in your template.

```html
<!-- Forms.md CSS -->
<link rel="stylesheet" type="text/css" href="path/to/formsmd/dist/css/formsmd.min.css" />
<!--
Or RTL version:
<link rel="stylesheet" type="text/css" href="path/to/formsmd/dist/css/formsmd.rtl.min.css" />
-->

<!-- The example uses both Composer and Formsmd. -->
<script src="path/to/formsmd/dist/js/composer.bundle.min.js"></script>
<script src="path/to/formsmd/dist/js/formsmd.bundle.min.js"></script>
```

***

## Usage

Add a `<div id="onboarding-form-container"></div>` to the page. The following example uses a bundler. If you loaded both browser scripts above, omit the two imports and run the remaining code after the container and scripts.

Choose **Other**, type a role, then choose **Founder**. The extra field should disappear. Continue to the next question and select **Recommendation** to see the conditional email step. Submissions require your own endpoint at `/api/onboard`. Use fictional answers when testing.

```javascript
import "formsmd/dist/css/formsmd.min.css"; // Or import formsmd.rtl.min.css in case of RTL
import { Composer, Formsmd } from "formsmd";
 
// Create form with ID and submission endpoint
const composer = new Composer({
  id: "onboarding-form",
  postUrl: "/api/onboard"
});
 
// Choice input for position
composer.choiceInput("position", {
  question: "What's your position?",
  choices: ["Product Manager", "Software Engineer", "Founder", "Other"],
  required: true
});
 
// Text input if user selects "Other" position
composer.textInput("positionOther", {
  question: "Other",
  required: true,
  labelStyle: "classic",
  displayCondition: {
    dependencies: ["position"],
    condition: "position == 'Other'"
  }
});
 
// Start new slide, progress indicator at 50%
composer.slide({
  pageProgress: "50%"
});
 
// Choice input for how user discovered the product
composer.choiceInput("referralSource", {
  question: "How did you hear about us?",
  choices: ["News", "Search Engine", "Social Media", "Recommendation"],
  required: true
});
 
// Start new slide, show only if user was recommended, progress indicator at 75%
composer.slide({
  jumpCondition: "referralSource == 'Recommendation'",
  pageProgress: "75%"
});
 
// Email input for recommender email address
composer.emailInput("recommender", {
  question: "Who recommended you?",
  description: "We may be able to reach out to them and provide a discount for helping us out."
});
 
// Initialize with template, container, and options
const formsmd = new Formsmd(
  composer.template,
  document.getElementById("onboarding-form-container"),
  {
    postHeaders: {
      Authorization: `Bearer ${localStorage.getItem("token")}`
    }
  }
);
formsmd.init();
```

## Build

Run the following to build the project:

```
npm run build
```

Make sure you have the dev dependencies installed.

## Test

Run the following to test the project:

```
npm run test
```

Again, make sure you have the dev dependencies installed.

## Contributing

See the [fork guide](CONTRIBUTING.md) for small examples to include in a report and how to check a conditional form. Verify the target branch before sending work upstream.

## License

**Forms.md** is [licensed under Apache-2.0](https://www.apache.org/licenses/LICENSE-2.0).
