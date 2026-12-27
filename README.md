# Sign-Up Page

![Status](https://img.shields.io/badge/status-planning-f9a825)
![The Odin Project](https://img.shields.io/badge/course-The%20Odin%20Project-a9792b)
![License](https://img.shields.io/badge/license-MIT-green)

A sign-up form mini project from [The Odin Project](https://www.theodinproject.com/). The goal is to rebuild the design below in HTML and CSS, with form validation and clear input states.

> **Status:** setup and planning. The repo holds the target design; the page itself comes next.

![Target design: a photo panel on the left and a sign-up form on the right](sign-up-form-design.png)

**Jump to:** [Design breakdown](#design-breakdown) · [Form fields](#form-fields) · [Roadmap](#roadmap) · [Get the files](#get-the-files)

## Design breakdown

```mermaid
flowchart LR
    P[Page] --> L[Left panel]
    P --> R[Right panel]
    L --> L1[Background photo]
    L --> L2[Logo band]
    L --> L3[Photo credit]
    R --> R1[Intro text]
    R --> R2[Form card]
    R --> R3[Create Account button]
    R --> R4[Log in link]
```

## Form fields

The six fields sit in a two-column grid.

| Left column | Right column |
|---|---|
| First name | Last name |
| Email | Phone number |
| Password | Confirm password |

<details>
<summary><b>Input states shown in the design</b></summary>

<br>

| State | Look |
|---|---|
| Default | Light grey border |
| Focused | Blue border with a soft shadow |
| Invalid | Red border, shown on both password fields |

</details>

## Roadmap

- [x] Create the repo and add the target design
- [ ] Write the page markup
- [ ] Build the two-panel layout
- [ ] Style the form and the button
- [ ] Add focus and invalid states
- [ ] Validate the fields and check that the passwords match

## Get the files

```bash
git clone https://github.com/agneya-na/sign-up-page.git
```

## Credits

- Design and brief: [The Odin Project](https://www.theodinproject.com/)
- Photo in the design: Halie West on [Unsplash](https://unsplash.com/)

Released under the [MIT License](LICENSE) by **Vansh Kasera** · [@agneya-na](https://github.com/agneya-na)
