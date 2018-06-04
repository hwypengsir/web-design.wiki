https://www.cnblogs.com/blogs-8888/p/6437350.html

var li = document.getElementsByTagName("li");
　　for(var i = 0; i < li.length; i++) {
  li[i].addEventListener("click",function () {
  console.log(i);
  })
}

var li = document.getElementsByTagName("li");
for(var i = 0; i < li.length; i++) {
    getConsole(i);
}
 
 
function getConsole(i){
    li[i].addEventListener("click", function() {
        console.log(i);
    });
     
}