First thing to do to add a custom attribute is to declare a styleable in XML. A styleable is an XML with a bunch of attributes that will be used by a custom view.

You will also need an attribute for the styleable to use. You can either add your own attribute (remember to prefix it) or reuse an existing one. Your attributes can be declared and then used in a styleable or declared and used at once. Reusing attributes is just as easy - just remember to use the same namespace, name and type as the original declaration.

```XML
<resources>
    // declaration
    <attr name="carbon_rippleColor" format="color"/>

    <declare-styleable name="ImageView">
        // usage
        <attr name="carbon_rippleColor"/>
        
        // declaration and usage in one line
        <attr name="carbon_rippleHotspot" format="boolean"/>
        
        // reuse of android attr, skip the type
        <attr name="android:menu"/>
    </declare-styleable>
</resources>
```

// finally the class
// call 4-argument superconstructor if API>21, 3-argument if API<21

public class ImageView extends android.widget.ImageView {

    public ImageView(Context context) {
        super(context, null, R.attr.carbon_imageViewStyle);
        initImageView(null, R.attr.carbon_imageViewStyle);
    }

    public ImageView(Context context, AttributeSet attrs) {
        super(context, attrs, R.attr.carbon_imageViewStyle);
        initImageView(attrs, R.attr.carbon_imageViewStyle);
    }

    public ImageView(Context context, AttributeSet attrs, int defStyleAttr) {
        super(context, attrs, defStyleAttr);
        initImageView(attrs, defStyleAttr);
    }

    @TargetApi(Build.VERSION_CODES.LOLLIPOP)
    public ImageView(Context context, AttributeSet attrs, int defStyleAttr, int defStyleRes) {
        super(context, attrs, defStyleAttr, defStyleRes);
        initImageView(attrs, defStyleAttr);
    }

    // on API<21 avoid short, popular names, like 'init' due to this bug in Dalvik:
    // https://stackoverflow.com/questions/23005656/android-method-with-default-package-visibility-overriding-shouldnt-work-but
    private void initImageView(AttributeSet attrs, int defStyleAttr) {
        if(attrs == null)
            return;
            
        // get attributes - these are merged from default style, theme style and inline attributes
        TypedArray a = getContext().obtainStyledAttributes(attrs, R.styleable.ImageView, defStyleAttr, R.style.carbon_ImageView);

        // note generated field names
        // there's no type safety, so you have to match getters and attribute types manually
        setRippleColor(a.getColorStateList(R.styleable.ImageView_carbon_rippleColor));
        setRippleHotspot(a.Boolean(R.styleable.ImageView_carbon_rippleHotspot, false));
        setMenu(a.getResourceId(R.styleable.ImageView_android_menu, 0);

        a.recycle();
    }
}

For a custom view, you may want to add a theme attribute. That attribute will be used by the view to read the default style provided by a theme. It's just a simple `reference` attribute, usually with a _style_ suffix.

```XML
<resources>
    // style reference for use in themes
    <attr name="carbon_imageViewStyle" format="reference"/>
</resources>
```

// declare a default style in styles.xml

<resources>
    <style name="carbon_ImageView">
        <item name="carbon_rippleColor">@null</item>
        <item name="carbon_rippleHotspot">false</item>
        <item name="android:menu">@menu/main</item>
    </style>
    
    // extend the default style of the view's parent class if there is one
    <style name="carbon_InputLayout" parent="carbon_RelativeLayout"/>
</resources>


// declare a theme in themes.xml, use the style attribute to set the style

<resources>
    <style name="carbon_Theme.Light" parent="Theme.MaterialComponents.Light">
        <item name="carbon_imageViewStyle">@style/carbon_ImageView</item>
    </style>
</resources>
