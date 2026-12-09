# নির্ভর

একটি standalone HTML website; build বা server-side runtime প্রয়োজন নেই।

## Render-এ deploy

1. GitHub-এ এই repository push করুন।
2. Render Dashboard-এ **New > Blueprint** বেছে repository connect করুন।
3. Render root-এর `render.yaml` পড়ে static site তৈরি ও deploy করবে।

`index.html`-ই publish directory-র entry page। Website-টি Google Fonts লোড করতে internet connection ব্যবহার করে।