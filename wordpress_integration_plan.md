# WordPress Integration Plan for SEO Renta Website

## Introduction
This document outlines the plan for converting the static HTML/CSS website into a custom WordPress theme. This will allow for easy content management and future scalability.

## Key Steps

### 1. **Theme Folder and Basic Files**
- Create a new folder for the theme in `wp-content/themes/` named `seorenta-theme`.
- Create the following essential files:
  - `style.css`: Contains theme information and CSS styles.
  - `index.php`: The main template file.
  - `header.php`: Contains the header section of the site.
  - `footer.php`: Contains the footer section of the site.
  - `sidebar.php`: Contains the sidebar section.
  - `functions.php`: Used to add features and functions to the theme.

### 2. **Splitting the HTML**
- Divide the existing `index.html` into `header.php`, `footer.php`, and `index.php`.
- `header.php`: Will contain everything from the start of the HTML document to the main content area.
- `footer.php`: Will contain everything from the end of the main content area to the end of the HTML document.
- `index.php`: Will contain the main content loop.

### 3. **WordPress Template Tags**
- Replace static HTML with WordPress template tags:
  - `<?php get_header(); ?>` in `index.php`.
  - `<?php get_footer(); ?>` in `index.php`.
  - `<?php get_sidebar(); ?>` where needed.
  - `<?php bloginfo('stylesheet_url'); ?>` to link the stylesheet.
  - `<?php bloginfo('name'); ?>` for the site title.
  - `<?php wp_head(); ?>` and `<?php wp_footer(); ?>` for plugins.

### 4. **The WordPress Loop**
- Implement the WordPress loop in `index.php` to display posts:
  ```php
  <?php if ( have_posts() ) : while ( have_posts() ) : the_post(); ?>
      // Post content goes here
  <?php endwhile; else : ?>
      <p><?php _e( 'Sorry, no posts matched your criteria.' ); ?></p>
  <?php endif; ?>
  ```

### 5. **Creating Page Templates**
- Create custom page templates for the existing pages (Employers, Specialists, Courses, etc.).
- For example, create `page-employers.php` and add a template header:
  ```php
  <?php /* Template Name: Employers Page */ ?>
  ```

### 6. **Enqueueing Scripts and Styles**
- Use `functions.php` to properly enqueue all CSS and JavaScript files:
  ```php
  function seorenta_scripts() {
      wp_enqueue_style( 'style-name', get_stylesheet_uri() );
      wp_enqueue_script( 'script-name', get_template_directory_uri() . '/js/example.js', array(), '1.0.0', true );
  }
  add_action( 'wp_enqueue_scripts', 'seorenta_scripts' );
  ```

### 7. **Custom Post Types and Fields**
- For the blog, courses, and other dynamic content, create custom post types and custom fields to make content management easier.
- Use plugins like **Advanced Custom Fields (ACF)** to create custom fields for pages and posts.

## Recommended Tools
- **Pinegrow Theme Converter**: A visual tool to convert HTML to a WordPress theme without extensive coding.
- **HTML to WordPress.io**: A service that can convert the site for a fee.
- **Local by Flywheel**: A local WordPress development environment.

## Conclusion
By following these steps, the static SEO Renta website can be successfully converted into a fully functional and manageable WordPress theme. This will provide a solid foundation for future content updates and feature additions.
