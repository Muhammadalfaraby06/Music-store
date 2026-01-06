# TODO: Implement Guest Restrictions and Homepage Improvements

## Current Status

-   Cart and checkout routes are already protected with auth middleware
-   Navbar has been cleaned up (About/Contact links removed)
-   Need to hide cart functionality for guests in views
-   Need to improve homepage design for music store

## Tasks to Complete

### 1. Hide Cart Functionality for Guests

-   [ ] Modify `resources/views/components/product-card.blade.php` to hide "Add to Cart" for guests
-   [ ] Modify `resources/views/products/show.blade.php` to hide cart form for guests
-   [ ] Add login prompts or disabled states for cart actions

### 2. Improve Homepage Design

-   [x] Update `resources/views/pages/home.blade.php` with more vibrant music-themed design
-   [x] Add better hero section with music instruments imagery
-   [x] Enhance color scheme and typography for music store appeal
-   [x] Add featured products section or testimonials

### 3. Remove Admin Functionality

-   [ ] Delete admin-related files and routes
-   [ ] Update user roles to only seller and user
-   [ ] Clean up policies and seeders

### 4. Testing

-   [ ] Test guest restrictions on cart/checkout
-   [ ] Verify homepage improvements
-   [ ] Ensure navbar is clean

## Files to Edit

-   resources/views/components/product-card.blade.php
-   resources/views/products/show.blade.php
-   resources/views/pages/home.blade.php
-   routes/web.php (remove admin routes)
-   app/Models/User.php (remove admin methods)
-   database/seeders/ (remove admin users)
-   app/Policies/ProductPolicy.php (remove admin permissions)
-   Delete admin directories and files

## Notes

-   Cart routes are already protected with auth middleware
-   Focus on UI changes to hide cart functionality for guests
-   Homepage should be more attractive for music instrument store
