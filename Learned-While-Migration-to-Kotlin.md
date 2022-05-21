- Error:`"AGPBI: {"kind":"error","text":"Default interface methods are only supported starting with Android N (--min-api 24): Landroidx/core/internal/view/SupportMenuItem;setTooltipText(Ljava/lang/CharSequence;)Landroid/view/MenuItem;","sources":[{}],"tool":"D8"}"
Solved by`

```
 compileOptions {
        sourceCompatibility JavaVersion.VERSION_1_8
        targetCompatibility JavaVersion.VERSION_1_8
    }

```
- 64K limit -> make `minSdk 21` so **multidex** is **enabled by default**.
- large size images -> generate different images using [appicon](https://appicon.co/#image-sets)

- use ViewModel delegation by ` implementation "androidx.fragment:fragment-ktx:1.3.6"`