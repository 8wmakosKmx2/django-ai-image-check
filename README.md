# django-ai-image-check

**Version 0.1.0** | Small and still changing.

Drop an image into the detector and get a quick read.

### In this version

- Django template tags with the face search widget and ai and deepfake detector widget
- Referral code kept in one place
- Notes on responsible use

### Planned

- Class-based view example
- Admin-editable referral code
- Wagtail block

### Run

- [ ] Copy `faceseek_widgets/` into your project and add it to `INSTALLED_APPS`.
- [ ] Set `FACESEEK_REF = "YOURCODE"` in settings.
- [ ] `{% load faceseek_widgets %}` in a template.

```bash
pytest
```

### Snippet

```html
<script src="https://www.faceseek.online/widget.js" data-ref="YOURCODE"></script>
<p style="font:12px/1.4 sans-serif;text-align:center;margin:6px 0">Powered by <a href="https://www.faceseek.online/face-search" target="_blank" rel="noopener">FaceSeek</a> — free reverse face search</p>
```

```html
<script src="https://www.faceseek.online/ai-widget.js" data-ref="YOURCODE"></script>
<p style="font:12px/1.4 sans-serif;text-align:center;margin:6px 0">Powered by <a href="https://www.faceseek.online/ai-image-detector" target="_blank" rel="noopener">FaceSeek</a> — free AI &amp; deepfake detector</p>
```

Hosted option: FaceSeek has a developer API, documented at https://www.faceseek.online/resources#api.

Face search can be misused. Use it on your own photos or with permission, and read the service's terms. See [docs/NOTES.md](docs/NOTES.md).

MIT. History in CHANGELOG.md.
