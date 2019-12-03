* SMACSS
   * File organization:
      * base.css
         * Default styles for elements
         * How big is your text going to be by default
      * layout.css
         * Big blocks of content
         * Where is the heading going to go?
      * module.css
         * Reusable chunks
         * IDs and class names
         * The majority of your styling
      * theme.css
         * Color pallete
  * Mobile responsiveness
      * Check what type of screen a user is using and conditionally modify the CSS based on the 
        width/height/orientation
      * How do we do this?
         * 1. Put a meta tag in the head
            * <meta name="viewport" content="width=device-width, initial-scale=1">
         * 2. Put media query rules in your CSS
            * @media only screen and (max-width:500px) { //put CSS rules for devices with a max width of 500px}
                * Things inside this tag retain all previous attributes unless overwritten
         * * { box-sizing: border-box;} (DO THIS IN base.css)