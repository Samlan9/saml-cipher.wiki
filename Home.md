Welcome to the saml-cipher wiki!

---

在找到對應的`.py`後，如何運行？

1.確保你有安裝了python(>=3.11)<br>
安裝教程：  
<div style="background-color: #0f1011; padding: 16px; border: 1px solid #22252a; border-radius: 6px; font-family: sans-serif; color: #f0f6fc; max-width: 800px;">
    <details>
        <summary style="font-weight: bold; cursor: pointer; user-select: none;">
            Windows
        </summary>
        <div style="background-color: #090a0b; border: 1px solid #2c313a; border-radius: 6px; padding: 12px; margin-top: 12px; font-family: monospace; color: #e6edf3; font-size: 14px;">
            前往<a href="https://www.python.org/downloads/">python官網</a>下載最新x64安裝包(例如：`Windows installer (64-bit)`)，之後對它點2下啟動它，然後再選`預設安裝`最為方便。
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

2.在終端機/Powershell執行 `pip install -r requirements.txt`

<div style="background-color: #0f1011; padding: 16px; border: 1px solid #22252a; border-radius: 6px; font-family: sans-serif; color: #f0f6fc; max-width: 800px;">
    <details>
        <summary style="font-weight: bold; cursor: pointer; user-select: none;">
            顯示了error: externally-managed-environment?
        </summary>
        <div style="background-color: #090a0b; border: 1px solid #2c313a; border-radius: 6px; padding: 12px; margin-top: 12px; font-family: monospace; color: #e6edf3; font-size: 14px;">
            這是因為在debian類似的linux distro系統需要python，為了避免衝突，故設定此限制。
            解決方式很簡單，只須把命另調整為<code>pip install -r requirements.txt --break-system-packages</code>即可。
        </div>
    </details>
</div>

---

3.用你喜歡的方式執行它，例如：`python encrypt.py`  

---

4.它就會提示你要輸入金鑰，如果沒有的話，就按Enter來建立一個  

---

5.遵照顯示步驟運行。  