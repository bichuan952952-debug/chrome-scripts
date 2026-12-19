可以。下面是一个可直接加载到 Chrome 的扩展：在 YouTube 视频页点击一次扩展图标，**有简体中文字幕就直接选用；没有就尝试用 YouTube 自带的「自动翻译 → 中文（简体）」**。

它不需要 API Key，也不会把视频或字幕发给第三方。如果视频没有任何字幕轨道，它不能从音频生成字幕。这个版本支持 YouTube 的中文和英文界面。

## 1. 创建扩展文件

新建一个文件夹 `youtube-chinese-subtitles`，把以下三个文件放进去。

### `manifest.json`

```json
{
  "manifest_version": 3,
  "name": "YouTube 一键中文字幕",
  "version": "1.0.0",
  "description": "一键开启 YouTube 简体中文字幕，必要时使用 YouTube 自动翻译。",
  "permissions": ["activeTab", "scripting"],
  "background": {
    "service_worker": "background.js"
  },
  "action": {
    "default_title": "一键开启中文字幕"
  }
}
```

### `background.js`

```js
const defaultTitle = "一键开启中文字幕";

chrome.action.onClicked.addListener(async (tab) => {
  if (tab.id == null) return;

  try {
    const url = new URL(tab.url || "");

    if (
      url.origin !== "https://www.youtube.com" ||
      url.pathname !== "/watch" ||
      !url.searchParams.has("v")
    ) {
      await chrome.action.setBadgeText({ tabId: tab.id, text: "YT" });
      await chrome.action.setTitle({
        tabId: tab.id,
        title: "请先打开 YouTube 普通视频播放页"
      });
      return;
    }

    await chrome.action.setBadgeText({ tabId: tab.id, text: "" });
    await chrome.action.setTitle({ tabId: tab.id, title: defaultTitle });

    await chrome.scripting.executeScript({
      target: { tabId: tab.id },
      files: ["translate.js"]
    });
  } catch (error) {
    console.warn("无法启动中文字幕扩展：", error);
    await chrome.action.setBadgeText({ tabId: tab.id, text: "!" }).catch(() => {});
    await chrome.action.setTitle({
      tabId: tab.id,
      title: "无法运行扩展，请刷新视频页后重试"
    }).catch(() => {});
  }
});
```

### `translate.js`

```js
(async () => {
  // 忽略操作尚未完成时的重复点击。
  if (globalThis.__ytChineseSubtitleRunning) return;
  globalThis.__ytChineseSubtitleRunning = true;

  const sleep = (ms) => new Promise((resolve) => setTimeout(resolve, ms));
  let player;

  async function waitFor(read, timeout = 2500) {
    const deadline = Date.now() + timeout;
    do {
      const result = read();
      if (result) return result;
      await sleep(80);
    } while (Date.now() < deadline);
    return null;
  }

  function notify(message) {
    const host = document.fullscreenElement || document.body;
    if (!host) return;
    document.getElementById("yt-zh-subtitle-toast")?.remove();

    const toast = document.createElement("div");
    toast.id = "yt-zh-subtitle-toast";
    toast.setAttribute("role", "status");
    toast.textContent = message;
    Object.assign(toast.style, {
      position: "fixed",
      left: "50%",
      top: "20px",
      transform: "translateX(-50%)",
      zIndex: "2147483647",
      maxWidth: "calc(100vw - 40px)",
      padding: "10px 16px",
      borderRadius: "8px",
      background: "rgba(24, 24, 24, 0.95)",
      color: "#fff",
      font: "14px/1.5 system-ui, sans-serif",
      pointerEvents: "none"
    });
    host.appendChild(toast);
    setTimeout(() => toast.remove(), 4200);
  }

  function visible(element) {
    return Boolean(
      element?.getClientRects().length &&
      getComputedStyle(element).visibility !== "hidden"
    );
  }

  const normalize = (text = "") =>
    text.normalize("NFKC").replace(/\s+/g, " ").trim();

  const subtitleLabel = /^(?:subtitles?(?:\s*\/\s*cc)?|字幕)(?:\s*\(\d+\))?$/i;
  const autoLabel = /^(?:auto[- ]translate|自动翻译|自動翻譯)$/i;
  const chineseLabel =
    /^(?:chinese\s*\(simplified\)|simplified chinese|简体中文|簡體中文|中文\s*\((?:简体|簡體)\))$/i;

  function menu() {
    const element = player?.querySelector(".ytp-settings-menu");
    return visible(element) ? element : null;
  }

  function findItem(matches) {
    for (const row of menu()?.querySelectorAll(".ytp-menuitem") || []) {
      if (!visible(row) || row.getAttribute("aria-disabled") === "true") {
        continue;
      }
      const label = normalize(row.querySelector(".ytp-menuitem-label")?.textContent);
      if (matches(label, row)) return row;
    }
    return null;
  }

  function directChinese(label) {
    return chineseLabel.test(
      label.replace(/\s*\((?:auto[- ]generated|自动生成|自動產生|自動生成)\)$/i, "")
    );
  }

  try {
    player = await waitFor(() => document.querySelector("#movie_player"), 4000);
    if (!player) throw new Error("播放器尚未加载，请稍后再试。");

    const settings = player.querySelector(".ytp-settings-button");
    if (!settings) throw new Error("找不到播放器设置按钮，请刷新后重试。");

    // 先开启原始字幕；YouTube 通常在开启后才提供自动翻译。
    const cc = player.querySelector(".ytp-subtitles-button");
    if (
      visible(cc) &&
      !cc.disabled &&
      cc.getAttribute("aria-disabled") !== "true" &&
      cc.getAttribute("aria-pressed") === "false"
    ) {
      cc.click();
      await waitFor(() => cc.getAttribute("aria-pressed") === "true", 1000);
    }

    // 如果用户已经打开了设置子菜单，先关闭再从顶层进入。
    if (menu()) {
      settings.click();
      if (!(await waitFor(() => !menu(), 1000))) {
        throw new Error("请先关闭播放器设置菜单，再点一次扩展。");
      }
    }
    settings.click();

    const subtitles = await waitFor(() => findItem((label) => subtitleLabel.test(label)));
    if (!subtitles) {
      if (menu()) settings.click();
      throw new Error("找不到字幕菜单。请确认视频有字幕，且 YouTube 界面为中文或英文。");
    }
    subtitles.click();

    const choice = await waitFor(() => {
      const direct = findItem(directChinese);
      if (direct) return { row: direct, needsTranslation: false };
      const auto = findItem((label) => autoLabel.test(label));
      return auto ? { row: auto, needsTranslation: true } : null;
    });

    if (!choice) {
      if (menu()) settings.click();
      throw new Error("这段视频没有可选的简体中文字幕，YouTube 也未提供自动翻译。");
    }

    if (choice.needsTranslation) {
      choice.row.click();
      const chinese = await waitFor(() => findItem((label) => chineseLabel.test(label)));
      if (!chinese) {
        if (menu()) settings.click();
        throw new Error("自动翻译列表里找不到「中文（简体）」。");
      }
      chinese.click();
      notify("已选择自动翻译：中文（简体）");
    } else {
      choice.row.click();
      notify("已选择简体中文字幕");
    }
  } catch (error) {
    notify(error.message || "无法开启中文字幕，请重试。");
    console.warn("一键中文字幕：", error);
  } finally {
    globalThis.__ytChineseSubtitleRunning = false;
  }
})();
```

## 2. 安装和使用

1. 在 Chrome 地址栏打开 `chrome://extensions/`。
2. 打开右上角的 **开发者模式**，点击 **加载已解压的扩展程序**。
3. 选择 `youtube-chinese-subtitles` 文件夹。
4. 在 Chrome 工具栏的拼图菜单里，把 **YouTube 一键中文字幕** 固定到工具栏。
5. 打开一个 YouTube 普通视频，点击扩展图标。如果扩展提示已选择中文，但画面暂时没有字幕，播放到有人说话的地方再看。

想用键盘一键开启，也可以在 `chrome://extensions/shortcuts` 为它设置快捷键。这个版本通过操作 YouTube 播放器菜单工作；如果 YouTube 改动菜单，它可能需要更新。
