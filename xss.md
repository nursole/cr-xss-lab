zm xss test file
line2

branch edit payload


DIFF XSS TEST
<img src=x onerror="window.__xssDiffImg=1">
<svg/onload="window.__xssDiffSvg=1"></svg>
<script>window.__xssDiffScript=1</script>
[x](javascript:window.__xssDiffLink=1)
</script>
