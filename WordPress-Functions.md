### Dynamic WordPress Titles

    Remove the <title> tag from your header.
    ```
    /*
     * Create Proper WordPress Titles
     */
     add_theme_support( 'title-tag' );
    ```
## Navigation Menus
#### Register Menu and Menus
```
// Register Menu 
function register_my_menu() {
  register_nav_menu('my-menu-id',__( 'Navigation Menu' ));
}

// Register Menus 
function register_my_menus() {
  register_nav_menus(
    array(
      'header-menu' => __( 'Header Menu' ),
      'extra-menu' => __( 'Extra Menu' )
    )
  );
}

add_action( 'init', 'register_my_menu' );
```

#### Display Menus on Theme

````
<?php wp_nav_menu( array( 'theme_location' => 'nav-menu' ) ); ?>
````
