# House of Lions website

The live site is https://houseoflions.in. It is a static site hosted free on GitHub Pages from the `main` branch. Any change pushed here goes live in about a minute.

## Pages

Home, About, Solutions, Work, Insights (three articles), Going global (Weingartner Advisory–House of Lions) and Contact.

## Editing

All the text lives in `build.py`: headlines, services, case studies, mentors, the Going global page and contact details. Edit it, then run:

```
python3 build.py
git add -A && git commit -m "what changed" && git push
```

- Design is in `assets/style.css`, behaviour in `assets/main.js`.
- After changing CSS or JS, raise `V = "..."` at the top of `build.py` by one, so browsers load the new version.
- Images: `assets/img` (studio photos), `assets/work` (client creatives and lion art), `assets/logos` (client logos; a `-white` version of each is there for dark backgrounds), `assets/global` (partner portraits), `assets/video`.
- Article text: `content/blogs/`.

## Domain and email

houseoflions.in is registered and managed at GoDaddy (My Products → houseoflions.in → DNS). Each change asks for a code texted to the phone ending 16361.

- A records for @: 185.199.108.153, 185.199.109.153, 185.199.110.153, 185.199.111.153
- CNAME www: iavnish0113.github.io
- Email records, which must stay as they are: MX smtp.secureserver.net (10) and mailstore1.secureserver.net (20), TXT `v=spf1 include:secureserver.net -all`, CNAME email → email.secureserver.net, SRV _autodiscover._tcp → autodiscover.secureserver.net (10, 1, 443).

## Contact form

The form sends to amit@houseoflions.in through FormSubmit, a free service. If it is down, the form offers the visitor a ready-written email instead.
