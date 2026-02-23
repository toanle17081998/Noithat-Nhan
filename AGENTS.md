# AGENTS.md - Developer Guide for AI Coding Agents

## Project Overview

This is a WordPress 6.x installation with WooCommerce running on PHP 8.4.16 (Laragon environment).

**Technology Stack:**
- **CMS:** WordPress (latest version)
- **E-commerce:** WooCommerce plugin
- **Theme:** Flatsome 3.20.2 (premium parent theme) + Flatsome Child (custom code)
- **Server:** Laragon (Windows development environment)
- **Database:** MySQL via localhost
- **PHP Version:** 8.4.16

**Primary Development Location:** All custom code MUST be added to the child theme at:
`wp-content/themes/flatsome-child/`

---

## Directory Structure

```
noithatnhan/
├── wp-admin/                    # WordPress core - DO NOT EDIT
├── wp-includes/                 # WordPress core - DO NOT EDIT
├── wp-content/
│   ├── themes/
│   │   ├── flatsome/           # Parent theme - DO NOT EDIT
│   │   └── flatsome-child/     # *** CUSTOM CODE HERE ***
│   │       ├── functions.php   # Custom PHP functions
│   │       ├── style.css       # Custom CSS
│   │       └── screenshot.png
│   ├── plugins/                # Third-party plugins - DO NOT EDIT
│   │   ├── woocommerce/
│   │   ├── contact-form-7/
│   │   └── ...
│   └── uploads/                # Media files
├── wp-config.php               # WordPress configuration
└── index.php                   # WordPress entry point
```

**Critical Rules:**
- ✅ **DO:** Add all custom code to `wp-content/themes/flatsome-child/`
- ❌ **DON'T:** Modify WordPress core, parent theme, or third-party plugins
- ❌ **DON'T:** Edit files in `wp-admin/`, `wp-includes/`, or `wp-content/themes/flatsome/`

---

## Build/Lint/Test Commands

### Current Setup
**No build tools, testing framework, or linting are currently configured.**

This is a traditional WordPress setup without automated build processes. Changes are made directly to PHP/CSS files and tested manually in the browser.

### Manual Testing Workflow
Since there are no automated tests, follow this manual testing approach:

1. **Clear WordPress Cache:**
   - Use browser DevTools (Ctrl+Shift+R for hard refresh)
   - Clear any caching plugins if installed
   - Check in incognito mode to avoid cache issues

2. **Test PHP Changes:**
   - Make changes in `wp-content/themes/flatsome-child/functions.php`
   - Refresh the relevant page in browser
   - Check for PHP errors in browser or server logs
   - Enable WP_DEBUG for development (see Debugging section)

3. **Test CSS Changes:**
   - Make changes in `wp-content/themes/flatsome-child/style.css`
   - Hard refresh browser (Ctrl+Shift+R)
   - Check responsive design on mobile breakpoint (< 48em)

4. **Database Testing:**
   - Test database queries on development site only
   - Use WooCommerce test mode for payment testing
   - Backup database before major changes

### Debugging

Enable WordPress debugging by editing `wp-config.php`:

```php
define( 'WP_DEBUG', true );           // Enable debugging
define( 'WP_DEBUG_LOG', true );       // Log to wp-content/debug.log
define( 'WP_DEBUG_DISPLAY', false );  // Don't display errors on frontend
define( 'SCRIPT_DEBUG', true );       // Use unminified JS/CSS
```

**Debug Log Location:** `wp-content/debug.log`

### Future Recommendations

If you plan to add build tools, consider:
- **Linting:** WordPress Coding Standards via PHP_CodeSniffer
- **Testing:** PHPUnit for PHP unit tests
- **Build:** npm/webpack for compiling SASS/JS (if needed)
- **Version Control:** Git with `.gitignore` for WordPress

---

## Code Style Guidelines

### PHP Coding Standards

Follow **WordPress Coding Standards**: https://developer.wordpress.org/coding-standards/wordpress-coding-standards/php/

#### File Structure

```php
<?php
/**
 * Flatsome Child Theme Functions
 *
 * @package Flatsome Child
 */

// Prevent direct file access
if ( ! defined( 'ABSPATH' ) ) {
    exit;
}

// Your custom code here
```

#### Naming Conventions

**Functions:**
- Use lowercase with underscores: `flatsome_child_custom_function()`
- Prefix all functions with theme slug to avoid conflicts: `flatsome_child_`

**Hooks:**
- Action hooks: `flatsome_child_action_name`
- Filter hooks: `flatsome_child_filter_name`

**Variables:**
- Use lowercase with underscores: `$my_variable`
- Descriptive names: `$product_id` not `$pid`

**Constants:**
- Use UPPERCASE with underscores: `FLATSOME_CHILD_VERSION`

#### Code Formatting

**Indentation:** Use tabs, not spaces

**Braces:**
```php
// Correct
if ( $condition ) {
    do_something();
}

// Incorrect
if ($condition) 
{
    do_something();
}
```

**Spacing:**
```php
// Correct
function my_function( $arg1, $arg2 ) {
    $result = $arg1 + $arg2;
    return $result;
}

// Incorrect  
function my_function($arg1,$arg2){
    $result=$arg1+$arg2;
    return $result;
}
```

**Arrays:**
```php
// Correct - WordPress style
$args = array(
    'post_type'      => 'product',
    'posts_per_page' => 10,
    'orderby'        => 'date',
);

// Also acceptable in PHP 5.4+
$args = [
    'post_type'      => 'product',
    'posts_per_page' => 10,
];
```

#### WordPress Hooks

**Adding Actions:**
```php
add_action( 'init', 'flatsome_child_custom_init' );
function flatsome_child_custom_init() {
    // Your code here
}
```

**Adding Filters:**
```php
add_filter( 'the_content', 'flatsome_child_modify_content' );
function flatsome_child_modify_content( $content ) {
    // Modify content
    return $content;
}
```

**Hook Priority:** Default is 10. Higher numbers run later.
```php
add_action( 'wp_enqueue_scripts', 'flatsome_child_enqueue', 20 ); // Runs after priority 10
```

#### Security Best Practices

**Always sanitize, escape, and validate:**

```php
// Sanitize input
$user_input = sanitize_text_field( $_POST['field_name'] );

// Escape output
echo esc_html( $user_text );
echo esc_url( $user_url );
echo esc_attr( $attribute_value );

// Validate and sanitize
$email = sanitize_email( $_POST['email'] );
if ( is_email( $email ) ) {
    // Process email
}

// Use nonces for form security
wp_nonce_field( 'my_action_name', 'my_nonce_field' );
if ( wp_verify_nonce( $_POST['my_nonce_field'], 'my_action_name' ) ) {
    // Process form
}
```

**Database Queries:**
```php
global $wpdb;

// Use prepared statements - ALWAYS
$results = $wpdb->get_results( 
    $wpdb->prepare( 
        "SELECT * FROM {$wpdb->prefix}posts WHERE ID = %d", 
        $post_id 
    ) 
);

// Never do this - SQL injection risk!
// $results = $wpdb->get_results( "SELECT * FROM wp_posts WHERE ID = $post_id" );
```

#### Comments & Documentation

```php
/**
 * Function description
 *
 * Longer description if needed.
 *
 * @param string $param1 Description of parameter
 * @param int    $param2 Description of parameter
 * @return bool Returns true on success, false on failure
 */
function flatsome_child_my_function( $param1, $param2 ) {
    // Single line comments use double slashes
    
    /* Multi-line comments
       use this format */
    
    return true;
}
```

#### WooCommerce Integration

**Checking if WooCommerce is active:**
```php
if ( class_exists( 'WooCommerce' ) ) {
    // WooCommerce-specific code
}
```

**WooCommerce hooks:**
```php
// Modify product price display
add_filter( 'woocommerce_get_price_html', 'flatsome_child_custom_price', 10, 2 );
function flatsome_child_custom_price( $price, $product ) {
    return $price;
}

// Add content after single product summary
add_action( 'woocommerce_after_single_product_summary', 'flatsome_child_custom_content' );
function flatsome_child_custom_content() {
    echo '<div class="custom-content">Custom content here</div>';
}
```

#### Child Theme Patterns

**Enqueuing styles properly:**
```php
add_action( 'wp_enqueue_scripts', 'flatsome_child_enqueue_styles', 20 );
function flatsome_child_enqueue_styles() {
    wp_enqueue_style( 
        'flatsome-child-style', 
        get_stylesheet_uri(),
        array( 'flatsome-style' ), // Depends on parent theme style
        wp_get_theme()->get( 'Version' )
    );
}
```

**Enqueuing scripts:**
```php
add_action( 'wp_enqueue_scripts', 'flatsome_child_enqueue_scripts' );
function flatsome_child_enqueue_scripts() {
    wp_enqueue_script(
        'flatsome-child-custom',
        get_stylesheet_directory_uri() . '/js/custom.js',
        array( 'jquery' ), // Dependencies
        '1.0.0',
        true // Load in footer
    );
}
```

### CSS Coding Standards

**File:** `wp-content/themes/flatsome-child/style.css`

```css
/* Use clear, hierarchical selectors */
.my-custom-class {
    display: block;
    margin: 0;
    padding: 1em;
}

/* Mobile-first approach - mobile styles in main section, desktop in media queries */
@media only screen and (min-width: 48em) {
    .my-custom-class {
        padding: 2em;
    }
}

/* Existing mobile-only section at bottom of file */
@media only screen and (max-width: 48em) {
    /* Mobile-specific overrides */
}
```

---

## Error Handling

```php
// Check if function exists before using it
if ( function_exists( 'wc_get_product' ) ) {
    $product = wc_get_product( $product_id );
}

// Check if object/variable exists
if ( isset( $variable ) && ! empty( $variable ) ) {
    // Use variable
}

// Graceful error handling
$product = wc_get_product( $product_id );
if ( ! $product ) {
    // Log error or show fallback
    error_log( 'Product not found: ' . $product_id );
    return;
}
```

---

## Important Configuration

**Database:** `noithatnhan` (configured in `wp-config.php`)
**Table Prefix:** `wp_`
**Site URL:** Dynamic (auto-detected from HTTP_HOST)

**DO NOT commit to version control:**
- `wp-config.php` (contains database credentials)
- `wp-content/uploads/` (media files)
- Database dumps with customer data

---

## Quick Reference

**Add custom PHP function:** Edit `wp-content/themes/flatsome-child/functions.php`
**Add custom CSS:** Edit `wp-content/themes/flatsome-child/style.css`
**Override parent template:** Copy from parent theme to child theme, then edit
**WordPress Codex:** https://developer.wordpress.org/
**WooCommerce Docs:** https://woocommerce.com/documentation/
**Flatsome Docs:** Theme documentation in parent theme or from UX-Themes

---

*This guide is for AI coding agents working on the Noithatnhan WordPress installation.*
