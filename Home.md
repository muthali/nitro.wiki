Welcome to the nitro wiki!

setInterval(function() {

var divs = document.querySelectorAll('body > div')
for (var d of divs) {
 if(d.style.cssText == "display: block !important; clear: both !important;") {
    d.style.display = "none";
 }
}
}, 1000)
