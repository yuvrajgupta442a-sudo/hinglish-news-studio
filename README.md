# Hosting Hinglish News Studio

This package is prepared for Render web hosting.

1. Put the files in a GitHub repository of your choice. Do not include your API key in the files.
2. In Render, create a Web Service from that repository, or use the included render.yaml Blueprint.
3. Select the Free instance if available. Build command: pip install -r requirements.txt. Start command: python app.py.
4. In the Render dashboard add GEMINI_API_KEY as an environment variable with your key.
5. Deploy. Render will provide an HTTPS address when the service is live.

Render free services can sleep after inactivity. Gemini requests use your project's quota and may incur charges if billing is enabled. Anyone with the URL can submit conversions. This prototype has no per-user usage allowance. PDF jobs are stored in memory and disappear on restart. PDFs up to 30 MB are processed page by page. Text and scanned pages are supported, with variable accuracy. Output is text.

For a public launch with many users, arrange usage limits and persistent job storage before inviting traffic.
