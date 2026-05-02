<!DOCTYPE html>
<html lang="zh-Hant">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>個人簡歷 | About Me</title>
    <style>
        /* 全域變數設定 */
        :root {
            --bg-color: #0f172a;
            --card-bg: #1e293b;
            --accent-color: #38bdf8;
            --text-main: #f8fafc;
            --text-muted: #94a3b8;
        }

        /* 基礎樣式 */
        body {
            font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica, Arial, sans-serif;
            background-color: var(--bg-color);
            color: var(--text-main);
            margin: 0;
            padding: 0;
            display: flex;
            justify-content: center;
            align-items: center;
            min-height: 100vh;
            box-sizing: border-box;
        }

        /* 主容器 */
        .profile-card {
            background: var(--card-bg);
            width: 100%;
            max-width: 600px;
            margin: 20px;
            padding: 40px;
            border-radius: 20px;
            box-shadow: 0 20px 40px rgba(0, 0, 0, 0.3);
            border: 1px solid #334155;
        }

        /* 頭部區域 */
        .header {
            display: flex;
            align-items: center;
            gap: 25px;
            border-bottom: 1px solid #334155;
            padding-bottom: 25px;
            margin-bottom: 25px;
        }

        .avatar {
            width: 90px;
            height: 90px;
            border-radius: 16px;
            object-fit: cover;
            border: 2px solid var(--accent-color);
        }

        .info h1 {
            margin: 0 0 5px 0;
            font-size: 1.8rem;
            letter-spacing: 1px;
        }

        .info .subtitle {
            color: var(--accent-color);
            font-size: 1rem;
            margin: 0;
            font-weight: 500;
        }

        /* 關於我與專長區塊 */
        .section {
            margin-bottom: 25px;
        }

        .section h2 {
            font-size: 1.1rem;
            color: var(--text-main);
            margin: 0 0 10px 0;
            text-transform: uppercase;
            letter-spacing: 1px;
        }

        .section p {
            color: var(--text-muted);
            font-size: 0.95rem;
            line-height: 1.6;
            margin: 0;
        }

        /* 標籤樣式 */
        .tags {
            display: flex;
            flex-wrap: wrap;
            gap: 8px;
            margin-top: 5px;
        }

        .tag {
            background: #1e293b;
            color: var(--accent-color);
            border: 1px solid rgba(56, 189, 248, 0.3);
            padding: 6px 14px;
            border-radius: 8px;
            font-size: 0.85rem;
            transition: all 0.2s ease;
        }

        .tag:hover {
            background: var(--accent-color);
            color: #0f172a;
            cursor: default;
        }

        /* 底部行動呼籲與連結 */
        .footer {
            display: flex;
            justify-content: space-between;
            align-items: center;
            border-top: 1px solid #334155;
            padding-top: 25px;
            margin-top: 10px;
        }

        .btn-contact {
            background-color: var(--accent-color);
            color: #0f172a;
            padding: 10px 24px;
            border-radius: 10px;
            text-decoration: none;
            font-weight: bold;
            font-size: 0.9rem;
            transition: opacity 0.2s;
        }

        .btn-contact:hover {
            opacity: 0.9;
        }

        .social-icons a {
            color: var(--text-muted);
            text-decoration: none;
            margin-left: 15px;
            font-size: 0.9rem;
            transition: color 0.2s;
        }

        .social-icons a:hover {
            color: var(--text-main);
        }

        /* 手機板適應 */
        @media (max-width: 480px) {
            .header {
                flex-direction: column;
                text-align: center;
                gap: 15px;
            }
            .footer {
                flex-direction: column;
                gap: 20px;
            }
            .social-icons a {
                margin: 0 10px;
            }
        }
    </style>
</head>
<body>

    <div class="profile-card">
        <div class="header">
            <img src="https://via.placeholder.com/150" alt="頭像" class="avatar">
            <div class="info">
                <h1>您的姓名</h1>
                <p class="subtitle">專業領域 / 核心能力</p>
            </div>
        </div>

        <div class="section">
            <h2>關於我 / About</h2>
            <p>
                在這裡寫下一段關於您的簡短介紹。例如：專注於解決問題與持續學習，擅長將繁複的流程轉化為清晰、有效率的解決方案，並熱衷於探索新技術與市場動態。
            </p>
        </div>

        <div class="section">
            <h2>核心專長 / Skills</h2>
            <div class="tags">
                <span class="tag">專長 A</span>
                <span class="tag">專長 B</span>
                <span class="tag">專長 C</span>
                <span class="tag">專長 D</span>
            </div>
        </div>

        <div class="footer">
            <a href="mailto:your-email@example.com" class="btn-contact">聯繫合作</a>
            <div class="social-icons">
                <a href="#">GitHub</a>
                <a href="#">LinkedIn</a>
                <a href="#">Blog</a>
            </div>
        </div>
    </div>

</body>
</html>
