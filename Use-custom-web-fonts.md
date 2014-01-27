In version 3.0.2 we made some significant changes to the themes settings. One of these changes effected how designers add custom web fonts to the theme.

Previously we relied on the google fonts api to supply custom fonts for the theme and there was a `fonts.liquid` file that contained the embed code to load these. After deciding that we use other web font services like [Typekit](https://typekit.com/) and [Fonts.com](http://www.fonts.com/) more, we had a rethink of how we handle this.

**Note:** the fonts.liquid file was removed in version 3.0.2

## Adding a custom web font to Bootstrapify

1. Gather your web fonts from your preferred service.

2. Paste the javascript embed or link code into the 'Custom font embed code' field under the Typography section in the theme settings.
![Custom font embed code](http://cdn.shopify.com/s/files/1/0228/4239/t/5/assets/custom_font_embed_code.png)

3. Apply your web font settings to the theme.
![Font settings](http://cdn.shopify.com/s/files/1/0228/4239/t/5/assets/font_settings.png)