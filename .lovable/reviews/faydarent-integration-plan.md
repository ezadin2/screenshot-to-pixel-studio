# FaydaRent audit and integration plan

## What I checked
- **Primary repository** (`starter-app-clone`): accessible. It uses the same stack as this project. It already has the public site, owner and renter dashboards, admin tools, sign-in, roles, listings, applications, agreements with QR checks, payments, chat, disputes, handover evidence, favourites and tests. Listings come from the FaydaRent service, and account data comes from its existing database connection.
- **Secondary repository** (`screenshot-perfect`): accessible. It is a redesigned fork of the primary project, not a separate design system. It has larger owner and renter dashboards, an improved workspace menu, profile settings, a booking progress tracker, an identity badge and English/Amharic switching.
- **Live app**: available. It matches the primary experience: homepage search, categories, featured rentals, trust section, how it works, neighborhoods, FAQ and listing pages.

## Important finding
This Lovable project is empty. It is **not** the `starter-app-clone` repository. I cannot push code into that GitHub repository from here, and Lovable cannot link an existing repository to this project.

## Pieces to reuse from the secondary repository
1. Workspace menu: icons, account menu, notification button and mobile drawer.
2. Dashboard panels, stat cards, status labels and tables that stack on phones.
3. Profile & settings panel, using the existing profile data and password reset.
4. Booking progress tracker for renter applications.
5. Identity verified badge.
6. Optional English/Amharic switching, if you want it.

## Pieces not to carry over
- The secondary repository falls back to demo sign-in and in-memory data when settings are missing. That must not be used.
- Entire owner and renter pages will not be copied wholesale. Each improvement will be checked against the primary actions so no working step is removed.

## Build order
1. Bring the primary project into the destination as the base.
2. Apply the emerald, ivory, champagne and charcoal styling.
3. Integrate the shared workspace pieces.
4. Integrate owner screens, then renter screens.
5. Refine the homepage, search, listing cards and listing details.
6. Check desktop, laptop, tablet and phone layouts, then run the existing tests.

## What is needed to test signed-in screens
A working connection to the existing FaydaRent account database, plus an owner and a renter account you can sign in with.
