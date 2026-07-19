# ShopZone Replica

This is a static website and a replica of the following Vercel e-commerce template:
[https://ecommerce-template-4.vercel.app/?#](https://ecommerce-template-4.vercel.app/?#)

This is the original website created using [Vercel]:
[https://shop-zone-replica.vercel.app/](https://shop-zone-replica.vercel.app/)

## Project Overview

This project replicates every single design detail of the target template using **Bootstrap 5** and custom styling for maximum responsiveness and high visual fidelity.

### Features

- **Zero Custom JavaScript**: Dynamic components like the carousel autoplay and navbar collapse dropdowns are powered entirely by Bootstrap's bundle JavaScript.
- **Fully Responsive Grid**: Designed to stack seamlessly on mobile screens and align inline on desktops.
- **Custom Color Palette**: Implements matching gradients, HSL colors, button borders, and hover micro-animations matching the original design.
- **Local Assets**: All images (headphones, sneakers, backpack, smart watch) and payment SVGs are referenced locally from `/templates/assets/`.

## Running Locally

You can run this project using any static file server, such as `http-server`:

```bash
npx http-server
```

Then visit `http://localhost:8080` in your browser.
