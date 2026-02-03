Glass 3D Card UI

A simple before vs after demonstration showing how a basic HTML div can be transformed into a modern 3D glassmorphism card using only CSS.

This project showcases:

Hover lift animation

Glass blur effect

Gradient border

3D depth with perspective

Preview
Before

Flat square div

No shadow

No interaction

After

3D glass card

Hover lift animation

Gradient border

Realistic depth and shadows

Tech Stack

HTML5

CSS3 (No frameworks, no JS)

Features
1. Glassmorphism

Uses backdrop-filter to create a frosted glass effect.

2. 3D Card Effect

Uses perspective() and rotateX() for depth.

3. Hover Lift

Smooth animation when hovering over the card.

4. Gradient Border

Created using a ::before pseudo-element.

Project Structure
/glass-3d-card
│
├── index.html
├── style.css
└── README.md

Installation & Usage

Clone the repository:

git clone https://github.com/Yaganti-Spandana/glass-3d-card.git


Open index.html in your browser.

That’s it — no build tools, no dependencies.

Code Snippets
Basic Card (Before)
<div class="card-before">
  Simple Card
</div>

<img width="336" height="328" alt="Screenshot 2026-02-03 093356" src="https://github.com/user-attachments/assets/11c5765a-ef23-45dd-9b38-8e8c9e27dffe" />

Glass Card (After)
<div class="card-after">
  <h3>Glass Card</h3>
  <p>Hover me ✨</p>
</div>

<img width="491" height="392" alt="Screenshot 2026-02-03 101235" src="https://github.com/user-attachments/assets/cba2b776-902a-4970-8631-450ab60d281c" />

Browser Support

Chrome ✔️

Edge ✔️

Firefox ⚠️ (partial support for backdrop-filter)

Safari ✔️

Customization

You can easily tweak:

Property	Effect
blur(12px)	Glass intensity
rotateX(8deg)	3D tilt
translateY(-12px)	Hover lift
linear-gradient()	Border colors
box-shadow	Depth
Learning Goals

This project helps you understand:

Modern UI design patterns

CSS pseudo-elements

3D transforms

Glassmorphism techniques

Hover micro-interactions

License

MIT License – free to use in personal and commercial projects.

Inspiration

Inspired by modern UI trends from:

Apple Vision Pro UI

Stripe

Vercel

Dribbble / Awwwards
