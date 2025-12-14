# YTMaster - Professional YouTube Analytics Tool

[中文](#中文) | [English](#english)

---

## English

### Overview

**YTMaster** is a professional YouTube analytics and content intelligence platform designed for content creators, marketers, and YouTube strategists. It provides comprehensive tools to discover viral content, analyze competitor channels, identify trending topics, and optimize content strategy with AI-powered insights.

### Key Features

- **📊 Long Video Analysis** - Intelligent scoring algorithm to identify high-potential videos with Viral Score, SEO Index, and engagement metrics
- **🎬 Shorts Analysis** - Specialized engine for short-form video optimization, discovering loop machines and viral patterns
- **🔍 Competitor Monitor** - Real-time tracking of competitor channels with latest video updates and growth trend analysis
- **📈 Trend Discovery** - Dual-engine system combining Google Trends + YouTube Popular to capture emerging content trends
- **🤖 AI Analysis** - Integrated OpenAI/Local AI for intelligent title translation, topic suggestions, and competitor strategy analysis
- **📥 Video Download** - Built-in yt-dlp engine supporting multiple formats without additional configuration

### System Requirements

- **OS**: Windows 10/11 (64-bit)
- **Python**: 3.9+ (for development)
- **RAM**: 4GB minimum, 8GB recommended
- **Storage**: 500MB for application + database space

### Installation

1. **Download Latest Release**
   - Visit [GitHub Releases](https://github.com/glorygeek/ytmaster/releases)
   - Download `YTMaster-v1.0.0.exe` or `YTMaster-v1.0.0.zip`

2. **Run the Application**
   - Extract the ZIP file (if downloaded)
   - Double-click `YTMaster.exe` to launch
   - Application will auto-initialize on first run

### Quick Start

#### Step 1: Get YouTube API Key
1. Visit [Google Cloud Console](https://console.cloud.google.com)
2. Create a new project
3. Enable **YouTube Data API v3**
4. Create an API key (Credentials → Create Credentials → API Key)

#### Step 2: Configure API Key
1. Open YTMaster → Settings
2. Paste your API Key
3. Click Save
4. **Free daily quota**: 10,000 units (resets at 0:00 Pacific Time)

#### Step 3: Get Cookies (Optional)
For enhanced features and member-only content access:
1. Install browser extension: [Get cookies.txt](https://chrome.google.com/webstore)
2. Login to YouTube
3. Export cookies.txt
4. Place in `user_data/` folder (auto-created on first run)

#### Step 4: Configure AI (Optional)
For AI-powered analysis features:
1. Settings → AI Configuration
2. Choose option:
   - **OpenAI**: Enter your API Key
   - **Local Ollama**: Enter `http://localhost:11434/v1`
3. Save configuration

### Data Storage

- **Location**: `C:\Users\<YourUsername>\AppData\Local\YTMaster`
- **Contents**: 
  - `database.db` - Local analytics database
  - `cache/` - Video thumbnails and metadata cache
  - `cookies.txt` - YouTube authentication (optional)
  - `config.json` - User settings
- **Privacy**: All data stored locally, never uploaded to cloud

### Troubleshooting

**Q: API quota runs out?**
- Enable "Power Mode" to use yt-dlp engine (no API quota consumed)
- Quota resets daily at 0:00 Pacific Time (16:00 Beijing Time)

**Q: Why do I need Cookies?**
- Cookies enable Power Mode and access to member-only content
- Recommended: Use a secondary account, update regularly

**Q: How to add competitor channels?**
- Supports multiple formats: channel URL, video URL, Shorts URL, @handle, channel ID
- Simply paste and the system auto-detects the format

**Q: Application won't start?**
- Ensure Windows Defender/Antivirus isn't blocking the application
- Try running as Administrator
- Check if port 8000 is available (for local services)

### License & Activation

YTMaster uses a license activation system:
- **Free Trial**: 7 days (full features)
- **Paid License**: Lifetime or subscription-based
- **Activation**: Automatic via internet connection
- **Offline Mode**: Limited features available without activation

### Support & Contact

- **Email**: aishowszz@gmail.com
- **GitHub Issues**: [Report bugs](https://github.com/glorygeek/ytmaster/issues)
- **Website**: [www.ytmaster.net](https://www.ytmaster.net)

### Version History

- **v1.0.0** (2024-12-14) - Initial release
  - Core analytics engine
  - Competitor monitoring
  - Trend discovery
  - AI integration
  - Video download support

### License

Proprietary Software - All rights reserved © 2024 YTMaster

---

## 中文

### 产品介绍

**YTMaster** 是一款专业的 YouTube 数据分析和内容智能平台，专为内容创作者、营销人员和 YouTube 策略师设计。提供全面的工具来发现爆款内容、分析竞品频道、识别热门趋势，并通过 AI 驱动的洞察优化内容策略。

### 核心功能

- **📊 长视频分析** - 智能评分算法，快速识别高潜力视频，包含 Viral Score、SEO 指数、互动分析
- **🎬 Shorts 分析** - 专为短视频优化的分析引擎，发现循环播放机器、吸粉黑洞等爆款内容
- **🔍 竞品监控** - 实时追踪竞争对手频道，获取最新视频动态，分析增长趋势
- **📈 趋势发现** - Google Trends + YouTube 热门双引擎，捕捉最新内容趋势
- **🤖 AI 分析** - 集成 OpenAI/本地 AI，智能翻译标题、生成选题建议、分析竞品策略
- **📥 视频下载** - 内置 yt-dlp 引擎，支持多种格式下载，无需额外配置

### 系统要求

- **操作系统**: Windows 10/11 (64位)
- **Python**: 3.9+ (开发用)
- **内存**: 最低 4GB，推荐 8GB
- **存储**: 应用 500MB + 数据库空间

### 安装步骤

1. **下载最新版本**
   - 访问 [GitHub Releases](https://github.com/glorygeek/ytmaster/releases)
   - 下载 `YTMaster-v1.0.0.exe` 或 `YTMaster-v1.0.0.zip`

2. **运行应用**
   - 解压 ZIP 文件（如已下载）
   - 双击 `YTMaster.exe` 启动
   - 首次运行会自动初始化

### 快速开始

#### 第一步：获取 YouTube API Key
1. 访问 [Google Cloud Console](https://console.cloud.google.com)
2. 创建新项目
3. 启用 **YouTube Data API v3**
4. 创建 API 密钥（凭证 → 创建凭证 → API 密钥）

#### 第二步：配置 API Key
1. 打开 YTMaster → 设置
2. 粘贴你的 API Key
3. 点击保存
4. **免费日配额**: 10,000 单位（每天太平洋时间 0:00 重置）

#### 第三步：获取 Cookies（可选）
用于增强功能和访问会员专属内容：
1. 安装浏览器扩展：[Get cookies.txt](https://chrome.google.com/webstore)
2. 登录 YouTube
3. 导出 cookies.txt
4. 放入 `user_data/` 文件夹（首次运行时自动创建）

#### 第四步：配置 AI（可选）
用于 AI 驱动的分析功能：
1. 设置 → AI 配置
2. 选择方案：
   - **OpenAI**: 输入你的 API Key
   - **本地 Ollama**: 输入 `http://localhost:11434/v1`
3. 保存配置

### 数据存储

- **位置**: `C:\Users\<你的用户名>\AppData\Local\YTMaster`
- **包含内容**:
  - `database.db` - 本地分析数据库
  - `cache/` - 视频缩略图和元数据缓存
  - `cookies.txt` - YouTube 认证信息（可选）
  - `config.json` - 用户设置
- **隐私**: 所有数据本地存储，不上传云端

### 常见问题

**Q: API 配额用完了怎么办？**
- 启用"强力模式"使用 yt-dlp 引擎（不消耗 API 配额）
- 配额每天太平洋时间 0:00（北京时间 16:00）重置

**Q: 为什么需要 Cookies？**
- Cookies 用于启用强力模式和访问会员专属内容
- 建议：使用小号账户，定期更新

**Q: 如何添加竞品频道？**
- 支持多种格式：频道链接、视频链接、Shorts 链接、@handle、频道 ID
- 直接粘贴，系统自动识别格式

**Q: 应用无法启动？**
- 确保 Windows Defender/杀毒软件未阻止应用
- 尝试以管理员身份运行
- 检查 8000 端口是否可用（本地服务用）

### 许可证与激活

YTMaster 使用许可证激活系统：
- **免费试用**: 7 天（完整功能）
- **付费许可**: 终身或订阅制
- **激活方式**: 通过网络连接自动激活
- **离线模式**: 未激活时功能受限

### 支持与联系

- **邮箱**: aishowszz@gmail.com
- **GitHub Issues**: [报告问题](https://github.com/glorygeek/ytmaster/issues)
- **官网**: [www.ytmaster.net](https://www.ytmaster.net)

### 版本历史

- **v1.0.0** (2024-12-14) - 首个版本发布
  - 核心分析引擎
  - 竞品监控功能
  - 趋势发现
  - AI 集成
  - 视频下载支持

### 许可证

专有软件 - 版权所有 © 2024 YTMaster

---

## 开发者信息

**Author**: YTMaster Team  
**Email**: aishowszz@gmail.com  
**Repository**: https://github.com/glorygeek/ytmaster  
**Website**: https://www.ytmaster.net

---

**Last Updated**: December 14, 2024
