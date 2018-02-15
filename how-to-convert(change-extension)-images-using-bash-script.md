```txt
from: image.bmp 
to: image.jpg
```

```bash
#!/bin/bash
for img in *.bmp; do
    filename=${img%.*}
    convert "$filename.bmp" "$filename.jpg"
done
