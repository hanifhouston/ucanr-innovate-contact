# UC ANR Innovate contact form

The contact form for [ucanr.edu/site/innovate/contact](https://ucanr.edu/site/innovate/contact),
hosted here so the page can embed it with CKEditor's iFrame tool.

Each message is emailed through [Web3Forms](https://web3forms.com) to the address the access key
belongs to (for now hrhouston@ucanr.edu, until the team inbox innovate@ucanr.edu exists). The
subject line carries the "What are you looking for?" answer, and Reply goes to the sender. Nothing
is stored anywhere else. The access key in `index.html` is public by design: it can only send to
that one address.

Embed:

```html
<iframe src="https://hanifhouston.github.io/ucanr-innovate-contact/" title="Contact UC ANR Innovate" width="100%" height="700"></iframe>
```

The source lives in the UC ANR Innovate website working folder at `tools/contact-form-embed/index.html`;
copy it here after changing it there.
