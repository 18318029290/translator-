<!DOCTYPE html>
<html>
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>英语复盘小助手</title>
  <style>
    body { padding: 20px; font-family: -apple-system, BlinkMacSystemFont, sans-serif; max-width: 600px; margin: 0 auto; background: #fafafa; }
    h2 { color: #333; }
    textarea { width: 100%; height: 100px; margin: 10px 0; padding: 10px; border: 1px solid #ccc; border-radius: 6px; }
    button { margin: 5px 5px 15px 0; padding: 8px 15px; background: #4CAF50; color: white; border: none; border-radius: 4px; cursor: pointer; }
    button:hover { background: #45a049; }
    #output { margin: 15px 0; padding: 12px; background: #e8f5e9; border-left: 4px solid #4CAF50; border-radius: 4px; }
    #report { background: #f9f9f9; padding: 15px; white-space: pre-wrap; border: 1px dashed #ccc; margin-top: 20px; }
  </style>
</head>
<body>

<h2>📝 输入中文，翻译成英文</h2>
<textarea id="input" placeholder="例如：请问能退款吗？"></textarea><br>
<button onclick="translate()">🔄 翻译</button>
<button onclick="saveAndShow()">💾 保存并显示</button>

<div id="output">翻译结果会显示在这里...</div>

<button onclick="generateReport()">📄 生成今日学习报告</button>
<button onclick="clearAll()">🗑️ 清空历史</button>

<div id="report"></div>

<script>
// ✅ 已填入你的百度翻译信息（请勿泄露密钥！）
const APP_ID = "20260102002531778";
const SECRET_KEY = "fggdLMAYswnAveUMfq7K";

// MD5 函数（百度签名必需）
function md5(string) {
  function md5_RotateLeft(lValue, iShiftBits) { return (lValue << iShiftBits) | (lValue >>> (32 - iShiftBits)); }
  function md5_AddUnsigned(lX, lY) { var lResult = (lX + lY) & 0xFFFFFFFF; return lResult; }
  function md5_F(x, y, z) { return (x & y) | ((~x) & z); }
  function md5_G(x, y, z) { return (x & z) | (y & (~z)); }
  function md5_H(x, y, z) { return (x ^ y ^ z); }
  function md5_I(x, y, z) { return (y ^ (x | (~z))); }
  function md5_FF(a, b, c, d, x, s, ac) { a = md5_AddUnsigned(a, md5_AddUnsigned(md5_AddUnsigned(md5_F(b, c, d), x), ac)); return md5_AddUnsigned(md5_RotateLeft(a, s), b); }
  function md5_GG(a, b, c, d, x, s, ac) { a = md5_AddUnsigned(a, md5_AddUnsigned(md5_AddUnsigned(md5_G(b, c, d), x), ac)); return md5_AddUnsigned(md5_RotateLeft(a, s), b); }
  function md5_HH(a, b, c, d, x, s, ac) { a = md5_AddUnsigned(a, md5_AddUnsigned(md5_AddUnsigned(md5_H(b, c, d), x), ac)); return md5_AddUnsigned(md5_RotateLeft(a, s), b); }
  function md5_II(a, b, c, d, x, s, ac) { a = md5_AddUnsigned(a, md5_AddUnsigned(md5_AddUnsigned(md5_I(b, c, d), x), ac)); return md5_AddUnsigned(md5_RotateLeft(a, s), b); }
  function md5_ConvertToWordArray(string) {
    var lWordCount, lMessageLength = string.length, lNumberOfWords_temp1 = lMessageLength + 8,
        lNumberOfWords_temp2 = (lNumberOfWords_temp1 - (lNumberOfWords_temp1 % 64)) / 64,
        lNumberOfWords = (lNumberOfWords_temp2 + 1) * 16, lWordArray = Array(lNumberOfWords - 1),
        lBytePosition = 0, lByteCount = 0;
    while (lByteCount < lMessageLength) {
      lWordCount = (lByteCount - (lByteCount % 4)) / 4;
      lBytePosition = (lByteCount % 4) * 8;
      lWordArray[lWordCount] = (lWordArray[lWordCount] | (string.charCodeAt(lByteCount) << lBytePosition));
      lByteCount++;
    }
    lWordCount = (lByteCount - (lByteCount % 4)) / 4;
    lBytePosition = (lByteCount % 4) * 8;
    lWordArray[lWordCount] = lWordArray[lWordCount] | (0x80 << lBytePosition);
    lWordArray[lNumberOfWords - 2] = lMessageLength << 3;
    lWordArray[lNumberOfWords - 1] = lMessageLength >>> 29;
    return lWordArray;
  }
  function md5_WordToHex(lValue) {
    var WordToHexValue = "", WordToHexValue_temp = "", lByte, lCount;
    for (lCount = 0; lCount <= 3; lCount++) {
      lByte = (lValue >>> (lCount * 8)) & 255;
      WordToHexValue_temp = "0" + lByte.toString(16);
      WordToHexValue = WordToHexValue + WordToHexValue_temp.substr(WordToHexValue_temp.length - 2, 2);
    }
    return WordToHexValue;
  }
  function md5_Utf8Encode(string) {
    string = string.replace(/\r\n/g, "\n");
    var utftext = "";
    for (var n = 0; n < string.length; n++) {
      var c = string.charCodeAt(n);
      if (c < 128) { utftext += String.fromCharCode(c); }
      else if ((c > 127) && (c < 2048)) {
        utftext += String.fromCharCode((c >> 6) | 192);
        utftext += String.fromCharCode((c & 63) | 128);
      } else {
        utftext += String.fromCharCode((c >> 12) | 224);
        utftext += String.fromCharCode(((c >> 6) & 63) | 128);
        utftext += String.fromCharCode((c & 63) | 128);
      }
    }
    return utftext;
  }
  var x = md5_ConvertToWordArray(md5_Utf8Encode(string)), a = 1732584193, b = -271733879, c = -1732584194, d = 271733878;
  for (var k = 0; k < x.length; k += 16) {
    var AA = a, BB = b, CC = c, DD = d;
    a = md5_FF(a, b, c, d, x[k + 0], 7, -680876936); d = md5_FF(d, a, b, c, x[k + 1], 12, -389564586); c = md5_FF(c, d, a, b, x[k + 2], 17, 606105819); b = md5_FF(b, c, d, a, x[k + 3], 22, -1044525330);
    a = md5_FF(a, b, c, d, x[k + 4], 7, -176418897); d = md5_FF(d, a, b, c, x[k + 5], 12, 1200080426); c = md5_FF(c, d, a, b, x[k + 6], 17, -1473231341); b = md5_FF(b, c, d, a, x[k + 7], 22, -45705983);
    a = md5_FF(a, b, c, d, x[k + 8], 7, 1770035416); d = md5_FF(d, a, b, c, x[k + 9], 12, -1958414417); c = md5_FF(c, d, a, b, x[k + 10], 17, -42063); b = md5_FF(b, c, d, a, x[k + 11], 22, -1990404162);
    a = md5_FF(a, b, c, d, x[k + 12], 7, 1804603682); d = md5_FF(d, a, b, c, x[k + 13], 12, -40341101); c = md5_FF(c, d, a, b, x[k + 14], 17, -1502002290); b = md5_FF(b, c, d, a, x[k + 15], 22, 1236535329);
    a = md5_GG(a, b, c, d, x[k + 1], 5, -165796510); d = md5_GG(d, a, b, c, x[k + 6], 9, -1069501632); c = md5_GG(c, d, a, b, x[k + 11], 14, 643717713); b = md5_GG(b, c, d, a, x[k + 0], 20, -373897302);
    a = md5_GG(a, b, c, d, x[k + 5], 5, -701558691); d = md5_GG(d, a, b, c, x[k + 10], 9, 38016083); c = md5_GG(c, d, a, b, x[k + 15], 14, -660478335); b = md5_GG(b, c, d, a, x[k + 4], 20, -405537848);
    a = md5_GG(a, b, c, d, x[k + 9], 5, 568446438); d = md5_GG(d, a, b, c, x[k + 14], 9, -1019803690); c = md5_GG(c, d, a, b, x[k + 3], 14, -187363961); b = md5_GG(b, c, d, a, x[k + 8], 20, 1163531501);
    a = md5_GG(a, b, c, d, x[k + 13], 5, -1444681467); d = md5_GG(d, a, b, c, x[k + 2], 9, -51403784); c = md5_GG(c, d, a, b, x[k + 7], 14, 1735328473); b = md5_GG(b, c, d, a, x[k + 12], 20, -1926607734);
    a = md5_HH(a, b, c, d, x[k + 5], 4, -378558); d = md5_HH(d, a, b, c, x[k + 8], 11, -2022574463); c = md5_HH(c, d, a, b, x[k + 11], 16, 1839030562); b = md5_HH(b, c, d, a, x[k + 14], 23, -35309556);
    a = md5_HH(a, b, c, d, x[k + 1], 4, -1530992060); d = md5_HH(d, a, b, c, x[k + 4], 11, 1272893353); c = md5_HH(c, d, a, b, x[k + 7], 16, -155497632); b = md5_HH(b, c, d, a, x[k + 10], 23, -1094730640);
    a = md5_HH(a, b, c, d, x[k + 13], 4, 681279174); d = md5_HH(d, a, b, c, x[k + 0], 11, -358537222); c = md5_HH(c, d, a, b, x[k + 3], 16, -722521979); b = md5_HH(b, c, d, a, x[k + 6], 23, 76029189);
    a = md5_HH(a, b, c, d, x[k + 9], 4, -640364487); d = md5_HH(d, a, b, c, x[k + 12], 11, -421815835); c = md5_HH(c, d, a, b, x[k + 15], 16, 530742520); b = md5_HH(b, c, d, a, x[k + 2], 23, -995338651);
    a = md5_II(a, b, c, d, x[k + 0], 6, -198630844); d = md5_II(d, a, b, c, x[k + 7], 10, 1126891415); c = md5_II(c, d, a, b, x[k + 14], 15, -1416354905); b = md5_II(b, c, d, a, x[k + 5], 21, -57434055);
    a = md5_II(a, b, c, d, x[k + 12], 6, 1700485571); d = md5_II(d, a, b, c, x[k + 3], 10, -1894986606); c = md5_II(c, d, a, b, x[k + 10], 15, -1051523); b = md5_II(b, c, d, a, x[k + 1], 21, -2054922799);
    a = md5_II(a, b, c, d, x[k + 8], 6, 1873313359); d = md5_II(d, a, b, c, x[k + 15], 10, -30611744); c = md5_II(c, d, a, b, x[k + 6], 15, -1560198380); b = md5_II(b, c, d, a, x[k + 13], 21, 1309151649);
    a = md5_II(a, b, c, d, x[k + 4], 6, -145523070); d = md5_II(d, a, b, c, x[k + 11], 10, -1120210379); c = md5_II(c, d, a, b, x[k + 2], 15, 718787259); b = md5_II(b, c, d, a, x[k + 9], 21, -343485551);
    a = md5_AddUnsigned(a, AA); b = md5_AddUnsigned(b, BB); c = md5_AddUnsigned(c, CC); d = md5_AddUnsigned(d, DD);
  }
  return md5_WordToHex(a) + md5_WordToHex(b) + md5_WordToHex(c) + md5_WordToHex(d);
}

// 翻译函数
async function translate() {
  const inputEl = document.getElementById("input");
  const outputEl = document.getElementById("output");
  const text = inputEl.value.trim();
  
  if (!text) {
    alert("请输入要翻译的中文！");
    return;
  }

  outputEl.innerText = "正在翻译...";
  
  const url = "https://fanyi-api.baidu.com/api/trans/vip/translate";
  const q = text;
  const from = "zh";
  const to = "en";
  const salt = new Date().getTime();
  const sign = md5(APP_ID + q + salt + SECRET_KEY);

  try {
    const res = await fetch(`${url}?q=${encodeURIComponent(q)}&from=${from}&to=${to}&appid=${APP_ID}&salt=${salt}&sign=${sign}`);
    const data = await res.json();

    if (data.error_code) {
      outputEl.innerHTML = `❌ 翻译失败：<br>${data.error_msg || '未知错误'}`;
      console.error("百度翻译错误:", data);
      return;
    }

    if (data.trans_result && data.trans_result[0]) {
      const en = data.trans_result[0].dst;
      outputEl.innerText = en;
      window.lastTranslation = { zh: text, en: en };
    } else {
      outputEl.innerText = "❌ 未返回翻译结果";
    }
  } catch (err) {
    outputEl.innerHTML = "❌ 网络错误，请检查是否通过 http:// 打开页面";
    console.error(err);
  }
}

// 保存记录
function saveAndShow() {
  if (!window.lastTranslation) {
    alert("请先翻译一句话！");
    return;
  }
  const history = JSON.parse(localStorage.getItem("history") || "[]");
  history.push({
    ...window.lastTranslation,
    time: new Date().toISOString()
  });
  localStorage.setItem("history", JSON.stringify(history));
  alert("✅ 已保存到本地！");
}

// 生成今日报告
function generateReport() {
  const today = new Date().toISOString().split("T")[0];
  const all = JSON.parse(localStorage.getItem("history") || "[]");
  const todays = all.filter(item => item.time.startsWith(today));
  
  const reportEl = document.getElementById("report");
  if (todays.length === 0) {
    reportEl.innerText = "📝 今天还没有翻译记录哦～";
    return;
  }

  let txt = `# ${today} 英语复盘\n\n`;
  todays.forEach((r, i) => {
    txt += `${i+1}. 中文：${r.zh}\n   English: ${r.en}\n\n`;
  });
  reportEl.innerText = txt;
}

// 清空历史
function clearAll() {
  if (confirm("确定清空所有翻译记录？")) {
    localStorage.removeItem("history");
    document.getElementById("report").innerText = "";
    alert("🗑️ 已清空");
  }
}
</script>

</body>
</html>
