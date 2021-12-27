Add this to the footer

```
@locale('dv')
<script src="{{ asset('js/jquery.thaana.min.js') }}"></script>
<script src="{{ asset('js/jtk.min.js') }}"></script>
<script src="{{ asset('js/dv.js') }}"></script>
@endlocale
```

And then add `lang` class to input element