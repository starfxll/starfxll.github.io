# html阅读md文件要插入代码
```
    <!-- 引入开源的marked.js渲染库，CDN直接加载不用本地存文件 -->
    <script src="https://cdn.jsdelivr.net/npm/marked/marked.min.js"></script>
    <script>
        // 从URL参数里拿到要加载的md文件路径，默认加载README.md
        const urlParams = new URLSearchParams(window.location.search);
        const mdFile = urlParams.get('file') || 'README.md';
        const contentDom = document.getElementById('content');

        // 强制禁用缓存，拉取最新的md文件内容
        fetch(mdFile, { cache: 'no-store' })
          .then(res => {
            if (!res.ok) {
                throw new Error(`文件加载失败，状态码：${res.status}`);
            }
            return res.text();
          })
          .then(text => {
            // 渲染Markdown内容到页面容器里
            contentDom.innerHTML = marked.parse(text);
          })
          .catch(err => {
            // 加载失败时显示友好提示，方便排查问题
            contentDom.innerHTML = `<p style="color: #dc2626; text-align: center;">❌ 加载失败：${err.message}<br>请确认md文件和index.html在仓库根目录下，路径填写正确</p>`;
          })
    </script>
    
    
```