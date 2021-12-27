Add this to the footer

```
@locale('dv')
<script src="{{ asset('js/jquery.thaana.min.js') }}"></script>
<script src="{{ asset('js/jtk.min.js') }}"></script>
<script src="{{ asset('js/dv.js') }}"></script>
@endlocale
```

Then add this to body tag
```
class="lang-{{ \App\Helpers\Translation\Enums\Languages::isRtl(app()->getLocale()) ? 'rtl' : 'ltr' }}"
```

And then add `lang` class to input element

usually you'd need _rtl.scss partial if not bootstrap 5 website (like in admin panel)