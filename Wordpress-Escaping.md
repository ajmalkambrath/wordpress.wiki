# Wordpress Escaping

Escaping is securing output

Escaping converts the special HTML characters to HTML entities so that they are displayed, instead of being executed.

### Escaping with Localization

Rather than using echo to output data, we can use WordPress localization functions, such as _e() or __().

```
esc_html_e( 'Hello World', 'text_domain' );    
             // same as   echo esc_html( __( 'Hello World', 'text_domain' ) );
_e(‘this is some message’, ‘twentyfourteen’);  
             // same as   echo __(‘this is a some message’, ‘twentyfourteen’);
printf( esc_html__( 'We deleted %d spam messages.', 'my-text-domain' ), $count );    
             // same as   echo 'We deleted $count spam messages.'
```

### esc_url() 
should be used on all URLs, including those in the 'src' and 'href' attributes of an HTML element.
```
<img src="<?php echo esc_url( $great_user_picture_url ); ?>" />
```

### esc_js() 
 is intended for inline Javascript.
```
<a href="#" onclick="<?php echo esc_js( $custom_js ); ?>">Click me</a>
```

### esc_attr()
can be used on everything else that's printed into an HTML element's attribute.
```
<ul class="<?php echo esc_attr( $stored_class ); ?>">
```

### esc_textarea()
encodes text for use inside a textarea element.
```
<textarea><?php echo esc_textarea( $text ); ?></textarea>
```

```
Tools used for SEO
SEMrush
ahref
appannie
SimilerWeb
BrightEdge
Google Search console
Google analytics
````