<div id="sidebar"></div>
<script>
  // 根据页面路径判断当前页面的语言
  var currentPagePath = location.pathname;
  var language = currentPagePath.includes("/CN_") ? "cn" : "en";
  
  // 根据语言加载相应的侧边导航栏
  var sidebar = document.getElementById("sidebar");
  if (language === "en") {
    // 加载英文侧边导航栏
    sidebar.innerHTML = '[English Sidebar](EN_Sidebar)';
  } else {
    // 加载中文侧边导航栏
    sidebar.innerHTML = '[中文侧边栏](CN_Sidebar)';
  }
</script>
