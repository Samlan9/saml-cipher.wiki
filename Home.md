# Welcome to the saml-cipher wiki!

---

在找到對應的`.py`後，如何運行？

### 1.確保你有安裝了python(>=3.11)<br>
安裝教程：  
<div style="background-color: #0f1011; padding: 16px; border: 1px solid #22252a; border-radius: 6px; font-family: sans-serif; color: #f0f6fc; max-width: 800px;">
    <details>
        <summary style="font-weight: bold; cursor: pointer; user-select: none;">
            Windows
        </summary>
        <div style="background-color: #090a0b; border: 1px solid #2c313a; border-radius: 6px; padding: 12px; margin-top: 12px; font-family: monospace; color: #e6edf3; font-size: 14px;">
            前往<a href="https://www.python.org/downloads/">python官網</a>下載最新x64安裝包(<code>Windows installer (64-bit)</code>)，之後對它點2下啟動它，然後再選`預設安裝`最為方便。
        </div>
    </details>
</div>
<div style="background-color: #0f1011; padding: 16px; border: 1px solid #22252a; border-radius: 6px; font-family: sans-serif; color: #f0f6fc; max-width: 800px;">
    <details>
        <summary style="font-weight: bold; cursor: pointer; user-select: none;">
            Linux
        </summary>
        <div style="background-color: #090a0b; border: 1px solid #2c313a; border-radius: 6px; padding: 12px; margin-top: 12px; font-family: monospace; color: #e6edf3; font-size: 14px;">
            Linux預設內建python，所以應該不會有找不到的問題。
        </div>
    </details>
</div>

---

### 2.下載<a href="https://github.com/Samlan9/saml-cipher/blob/main/requirements.txt">requirements.txt</a>並在終端機/Powershell執行 <br>
##### 2-1.Windows:`cd %USERPROFILE%/Downloads` <br>
##### 2-2.Linux:`cd ~/Downloads`<br>
##### 不論個版本，最終都必須運行：`pip install -r requirements.txt`<br>

<div style="background-color: #0f1011; padding: 16px; border: 1px solid #22252a; border-radius: 6px; font-family: sans-serif; color: #f0f6fc; max-width: 800px;">
    <details>
        <summary style="font-weight: bold; cursor: pointer; user-select: none;">
            顯示了error: externally-managed-environment?
        </summary>
        <div style="background-color: #090a0b; border: 1px solid #2c313a; border-radius: 6px; padding: 12px; margin-top: 12px; font-family: monospace; color: #e6edf3; font-size: 14px;">
            這是因為在debian類似的linux distro系統需要python，為了避免衝突，故設定此限制。
            解決方式很簡單，只須把指令調整為<code>pip install -r requirements.txt --break-system-packages</code>即可。
        </div>
    </details>
</div>

---

### 3.用你喜歡的方式執行它，例如：`python encrypt.py`  或直接對`.py`檔案點2下。

---

### 4.它就會提示你要輸入金鑰，如果沒有的話，就按Enter來建立一個。  

---

### 5.遵照顯示步驟運行。  

---
---

## 名詞解釋：
#### 公鑰 私鑰

把它們想像成你家門口的**專屬信箱**：

* **公鑰 ＝ 信箱的「地址」與「投信口」** 任何人都可以知道你的地址，也可以把信從投信口丟進去。
  *特性：**公開**的，大家知道也無所謂（包含要偷你資料的駭客和陌生人知道也無所謂）。*
* **私鑰 ＝ 打開信箱底部的「實體鑰匙」**
  全宇宙只有你擁有這把鑰匙，只有你能打開信箱把信拿出來看。
  *特性：**私密**的，絕對不能弄丟或給別人，否則他人就可以竊取你的機密訊息*

公鑰和私鑰是**成對出現**的，常見的用途有兩種：

###### 1. 寄送秘密信件（安全傳輸）
> **「用公鑰鎖上，只有私鑰打得開」**
* 朋友小明想寄一封私密信給你，他會拿你的**公鑰**把內容鎖上。
* 這封信在網路上就算被駭客截走，駭客也打不開，因為全世界只有你的**私鑰**能解開它。

###### 2. 數位簽名（身分驗證）
> **「用私鑰蓋章，大家用公鑰都能驗明正身」**
* 當你想證明某份合約「真的是你簽署的」，你用自己的**私鑰**蓋上一個數位印章。
* 所有人都可以拿你的**公鑰**來核對，只要對得起來，就能 100% 確定這份文件不是別人偽造的。