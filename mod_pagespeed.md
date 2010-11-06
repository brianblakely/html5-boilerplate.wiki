mod_pagespeed is a Apache HTTP Server module developed by Google and released as open source. In short, mod_pagespeed has the potential to make your websites load twice as fast as they did before.

By default mod_pagespeed uses a core set of filters that are generally safe for most web sites. They are:

add_head 
combine_css  
rewrite_css
rewrite_javascript
inline_css
inline_javascript
rewrite_images
insert_img_dimensions
extend_cache

More info on the official site: http://code.google.com/speed/page-speed/docs/using_mod.html


Currently many big hosting, CDN service companies (Go Daddy. Dreamhost) are adopting the module.

For Dreamhost users, you can enable the module by reading the post below:
http://blog.dreamhost.com/2010/11/04/mod_pagespeed-now-available/

For Go Daddy and Cotendo users, more info here: 
http://googlecode.blogspot.com/2010/11/make-your-websites-run-faster.html