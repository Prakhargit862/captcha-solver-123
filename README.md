# Captcha Solver Demo

This is a simple single-page HTML application designed to demonstrate a basic captcha challenge interface using Tailwind CSS for styling. It features a placeholder for a captcha image and an input field for the user to submit their solution.

## Features

*   **Responsive Design:** Built with Tailwind CSS, ensuring a consistent experience across various devices.
*   **Dynamic Image Loading:** The application can display a captcha image either from a default `sample.png` file or from a URL provided as a query parameter (`?url=https://.../image.png`).
*   **Client-Side "Solver" Demonstration:** Includes a very basic client-side logic to "solve" the `sample.png` captcha.

## Captcha Solver Logic (Client-Side Limitations)

It is crucial to understand that the "solver" implemented here is **not a real image recognition CAPTCHA solver**. For the `sample.png` image provided (which displays "ADCR3"), the client-side JavaScript simply checks if the user's input matches "ADCR3" (case-insensitive).

*   If the application is displaying `sample.png` (either by default or if `sample.png` is specified via the `url` parameter), entering "ADCR3" will be marked as correct.
*   If *any other image* is loaded via the `?url=` parameter, the client-side logic cannot process it to extract text. In such cases, a message will indicate that a robust OCR engine (typically server-side) would be required for actual solving.

This setup is intended to show the UI and basic interaction, not to provide a functional OCR solution.

## Usage

1.  **Open `index.html`:** Simply open the `index.html` file in your web browser.
2.  **Default Captcha:** By default, it will load `sample.png`. Enter "ADCR3" into the input field and click "Submit" to see the "Correct!" message.
3.  **Load Custom Captcha Image:** You can provide a custom image URL using the `url` query parameter. For example:
    `index.html?url=https://example.com/some-captcha-image.png`
    Note that for custom images, the client-side "solver" will not be able to validate the input against the image content.

## Technologies Used

*   HTML5
*   Tailwind CSS (via CDN)
*   JavaScript

## License

This project is open-source and available under the MIT License.