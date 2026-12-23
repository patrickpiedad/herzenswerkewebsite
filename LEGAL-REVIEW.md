# Legal notice and privacy review — do not publish drafts

The two legal routes are drafts with explicit placeholders and noindex. Do not remove the notice/noindex or merge into the deployed branch until the owner has confirmed the items below. These texts are based on the website source, not a legal determination or an audit of account settings.

## Required owner decisions

- Confirm the actual operator of Herzens Werke, full name, legally serviceable address, direct contact option(s), and if applicable form of business, registration, representatives, VAT or business identification number. Do not enter a private tax number. Assess whether additional commercial/consumer information is required based on how commissions and orders are concluded.
- Confirm the data controller, and the data protection officer (if legally required).
- Verify production hosting, Netlify Forms detection, spam protection, notification destinations and all recipients/processor roles. Check the email provider, contracts and transfer arrangements. Verify actual service configuration including analytics/cookies and any third-party resources injected by hosting.
- Establish actual retention and deletion for access logs, form submissions, email, backups, order-related documents and statutory obligations. Netlify recommends regular export/deletion of form submissions containing personal information.
- Verify country of processing and safeguards (including any EU-US DPF certification or contractual safeguards, where applicable). Describe how people can obtain copies of safeguards.
- Check whether explicitly selected language/theme storage is exempt under TDDDG § 25; if not, use appropriate consent or non-persistent settings. Check profiling and automated decision-making, and any required transparency for personal information appearing in gallery content (e.g. rights to publish images of people or commissioned personal items).
- Confirm rights/contact details, competent supervisory authority, and obtain appropriate legal review. Remove all placeholder and draft text and the noindex flag from approved legal pages only once ready to publish.

## References

- [DDG § 5](https://www.gesetze-im-internet.de/ddg/__5.html)
- [DSGVO in German, especially Arts. 6, 13, 15–22, 28, 44–49 and 77](https://eur-lex.europa.eu/legal-content/DE/TXT/?uri=CELEX%3A32016R0679)
- [TDDDG § 25](https://www.gesetze-im-internet.de/ttdsg/__25.html)
- [Netlify Forms: submissions and managing personally identifiable information](https://docs.netlify.com/manage/forms/submissions/)
- [Netlify DPA](https://www.netlify.com/pdf/netlify-dpa.pdf)
- [Netlify privacy information](https://www.netlify.com/privacy/)
- [BayLDA complaints](https://www.lda.bayern.de/de/beschwerde.html)

## Technical changes

The existing Geist and Shadows Into Light fonts are imported from Fontsource npm packages. Font-preview-only font styles are imported in the preview page. The build bundles the font files locally; the corresponding package licenses are included in `public/font-licenses.txt` and should be refreshed when font packages are updated. The theme preference is no longer automatically written when a visitor has not chosen a theme.
