# Team Member Template

## Template File

```markdown
---
layout: page

first_name:
last_name:
position:
photo:
email:
social:
  - icon: facebook-f
    link:
    handle:
  - icon: twitter
    link:
    handle:
  - icon: github
    link:
    handle:
  - icon: linkedin-in
    link:
    handle:
  - icon: instagram
    link:
    handle:
  - icon: twitch
    link:
    handle:
  - icon: dev
    link:
    handle:
  - icon: youtube
    link:
    handle:

write_up:
  - paragraph:
  - paragraph:

facts:
  - fact: 
    icon: 
  - fact: 
    icon: 
  - fact: 
    icon: 
  - fact: 
    icon: 
  - fact: 
    icon: 
---

{% include about_us/team_member.html %}


```

## Comments

All Team Member files are located in the `/all-collections/_our-team` directory. To add a new Team Member, copy the entire code block above and paste it into a new file in that directory with title formatted `firstname-lastname.md`.

Add the corresponding content next to each variable in the file, or if there is none, leave it blank without trailing spaces. The following variables have specific formatting requirements:

- The `photo:` variable will have a link to the Team Member's profile picture. It should be titled the same as this file and should be stored in the `/assets/img/people` directory. Example: `photo: /assets/img/people/sean-marcia.png`
- The `social:` variable has nested variables for each social media platform developers commonly use. The icon is already set for each platform, just complete the `link:` and `handle:` portions. For handles that start with a @ symbol, you must enclose the entire thing in quotation marks. Example: `handle: "@RubyforGood"`
- Under the `write_up:` variable we have nested `paragraph:` variables. This is what separates the content into paragraphs on the Team Member's page. You can add `paragraph:` variables as needed, just make sure they're all nested one level under the `write_up:` variable and are preceded by a dash and a space like in the template above. Also each paragraph's content should be enclosed in quotes.
- The `facts:` variable holds the content that makes up the "More Than Meets the Eye" section on the Team Member's page. Split their "fun facts" up into quips to enter for each `fact:` variable (we're going for 3–5 per person) and then search [Font Awesome's free icons](https://fontawesome.com/icons?d=gallery&s=solid&m=free) for an appropriate icon to display. Just enter the name displayed under the icon you find and it should render correctly on the page.