# zhangkederiji
一个日记项目
```html
<!DOCTYPE html>
<html lang="zh-CN" class="light">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>拾光日记 - 记录生活点滴</title>
    <!-- 引入 Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- 引入 Google Fonts: Noto Serif SC 用于标题/正文，Inter 用于数字/UI -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600&family=Noto+Serif+SC:wght@400;600;700&display=swap" rel="stylesheet">
    
    <!-- Tailwind 自定义配置 -->
    <script>
        tailwind.config = {
            darkMode: 'class',
            theme: {
                extend: {
                    fontFamily: {
                        sans: ['Inter', '-apple-system', 'BlinkMacSystemFont', '"PingFang SC"', '"Microsoft YaHei"', 'sans-serif'],
                        serif: ['"Noto Serif SC"', 'Georgia', 'serif'],
                    },
                    colors: {
                        paper: {
                            50: '#FAF8F5',
                            100: '#F2EFE9',
                            200: '#E6E0D6',
                            300: '#D4CCC0',
                        },
                        ink: {
                            700: '#4A453E',
                            800: '#332E28',
                            900: '#1F1B18',
                        },
                        warm: {
                            400: '#D98E54',
                            500: '#C4773D',
                        }
                    }
                }
            }
        }
    </script>

    <style>
        /* 自定义滚动条 */
        ::-webkit-scrollbar { width: 6px; height: 6px; }
        ::-webkit-scrollbar-track { background: transparent; }
        ::-webkit-scrollbar-thumb { background: rgba(156, 163, 175, 0.35); border-radius: 9999px; }
        ::-webkit-scrollbar-thumb:hover { background: rgba(156, 163, 175, 0.55); }
        
        input[type="date"]::-webkit-calendar-picker-indicator { cursor: pointer; opacity: 0.6; transition: opacity 0.2s; }
        .dark input[type="date"]::-webkit-calendar-picker-indicator { filter: invert(1); }
        input[type="date"]::-webkit-calendar-picker-indicator:hover { opacity: 1; }

        .no-scrollbar::-webkit-scrollbar { display: none; }
        .no-scrollbar { -ms-overflow-style: none; scrollbar-width: none; }

        .fade-in { animation: fadeIn 0.22s ease-out forwards; }
        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(4px); }
            to { opacity: 1; transform: translateY(0); }
        }

        /* 录音波形动画 */
        @keyframes waveBar {
            0%, 100% { height: 6px; }
            50% { height: 22px; }
        }
        .wave-bar { animation: waveBar 0.8s ease-in-out infinite; }

        /* 思维导图画布点阵背景 */
        .mindmap-grid {
            background-image: radial-gradient(rgba(120, 113, 108, 0.18) 1px, transparent 1px);
            background-size: 24px 24px;
        }
        .dark .mindmap-grid {
            background-image: radial-gradient(rgba(212, 212, 216, 0.12) 1px, transparent 1px);
            background-size: 24px 24px;
        }

        /* 壁纸生效时的毛玻璃容器 */
        body.has-wallpaper #sidebar {
            background-color: rgba(250, 248, 245, var(--glass-opacity, 0.78));
            backdrop-filter: blur(var(--glass-blur, 14px));
            -webkit-backdrop-filter: blur(var(--glass-blur, 14px));
        }
        .dark body.has-wallpaper #sidebar {
            background-color: rgba(26, 26, 29, var(--glass-opacity, 0.78));
        }
        body.has-wallpaper #editorPanel {
            background-color: rgba(255, 255, 255, var(--glass-opacity, 0.78));
            backdrop-filter: blur(var(--glass-blur, 14px));
            -webkit-backdrop-filter: blur(var(--glass-blur, 14px));
        }
        .dark body.has-wallpaper #editorPanel {
            background-color: rgba(22, 22, 24, var(--glass-opacity, 0.78));
        }
        body.has-wallpaper #mindmapPanel {
            background-color: rgba(250, 248, 245, var(--glass-opacity, 0.85));
            backdrop-filter: blur(var(--glass-blur, 12px));
            -webkit-backdrop-filter: blur(var(--glass-blur, 12px));
        }
        .dark body.has-wallpaper #mindmapPanel {
            background-color: rgba(22, 22, 24, var(--glass-opacity, 0.85));
        }
    </style>
</head>
<body class="bg-paper-50 text-ink-800 dark:bg-[#1A1A1D] dark:text-[#E8E6E3] transition-colors duration-300 antialiased overflow-hidden selection:bg-warm-400/30 relative">

    <!-- 全局壁纸背景层 -->
    <div id="wallpaperLayer" class="fixed inset-0 z-0 bg-cover bg-center bg-no-repeat transition-all duration-500 pointer-events-none"></div>

    <!-- 应用主容器 -->
    <div id="app" class="relative z-10 flex h-screen w-full overflow-hidden">
        
        <!-- 左侧边栏：日记列表、搜索、筛选与工具 -->
        <aside id="sidebar" class="w-full md:w-[340px] lg:w-[380px] flex-shrink-0 flex flex-col h-full border-r border-paper-200 dark:border-zinc-800 bg-paper-50 dark:bg-[#1E1E22] transition-all duration-300 z-20">
            
            <!-- 顶部标题栏与操作按钮 -->
            <header class="px-4 pt-5 pb-3 flex items-center justify-between flex-shrink-0">
                <div class="flex items-center gap-2.5">
                    <div class="w-8 h-8 rounded-xl bg-warm-400/15 text-warm-500 dark:bg-warm-400/20 dark:text-warm-400 flex items-center justify-center flex-shrink-0">
                        <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 6.253v13m0-13C10.832 5.477 9.246 5 7.5 5S4.168 5.477 3 6.253v13C4.168 18.477 5.754 18 7.5 18s3.332.477 4.5 1.253m0-13C13.168 5.477 14.754 5 16.5 5c1.747 0 3.332.477 4.5 1.253v13C19.832 18.477 18.247 18 16.5 18c-1.746 0-3.332.477-4.5 1.253"></path>
                        </svg>
                    </div>
                    <div class="min-w-0">
                        <h1 class="font-serif font-bold text-lg tracking-wide leading-tight truncate">拾光日记</h1>
                        <p id="diaryCountText" class="text-[11px] text-zinc-500 dark:text-zinc-400">共 0 篇日记</p>
                    </div>
                </div>

                <div class="flex items-center gap-1">
                    <!-- 思维导图切换按钮 -->
                    <button id="toggleMindmapBtn" title="思维导图工作台" class="p-2 rounded-xl text-zinc-500 hover:bg-paper-100 hover:text-warm-500 dark:text-zinc-400 dark:hover:bg-zinc-800 dark:hover:text-warm-400 transition-colors">
                        <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="1.8" d="M7 12h4m0 0V7a2 2 0 012-2h3m-5 7v5a2 2 0 002 2h3M7 12a2 2 0 11-4 0 2 2 0 014 0zm11-7a2 2 0 110 4 2 2 0 010-4zm0 10a2 2 0 110 4 2 2 0 010-4z"></path>
                        </svg>
                    </button>
                    <!-- 自定义壁纸/外观设置按钮 -->
                    <button id="wallpaperBtn" title="自定义壁纸与外观" class="p-2 rounded-xl text-zinc-500 hover:bg-paper-100 hover:text-ink-800 dark:text-zinc-400 dark:hover:bg-zinc-800 dark:hover:text-zinc-200 transition-colors">
                        <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="1.8" d="M4 16l4.586-4.586a2 2 0 012.828 0L16 16m-2-2l1.586-1.586a2 2 0 012.828 0L20 14m-6-6h.01M6 20h12a2 2 0 002-2V6a2 2 0 00-2-2H6a2 2 0 00-2 2v12a2 2 0 002 2z"></path>
                        </svg>
                    </button>
                    <!-- 备份/数据菜单按钮 -->
                    <button id="dataMenuBtn" title="数据备份与导出" class="p-2 rounded-xl text-zinc-500 hover:bg-paper-100 hover:text-ink-800 dark:text-zinc-400 dark:hover:bg-zinc-800 dark:hover:text-zinc-200 transition-colors">
                        <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="1.8" d="M4 16v1a3 3 0 003 3h10a3 3 0 003-3v-1m-4-8l-4-4m0 0L8 8m4-4v12"></path>
                        </svg>
                    </button>
                    <!-- 主题切换按钮 -->
                    <button id="themeToggleBtn" title="切换深浅模式" class="p-2 rounded-xl text-zinc-500 hover:bg-paper-100 hover:text-ink-800 dark:text-zinc-400 dark:hover:bg-zinc-800 dark:hover:text-zinc-200 transition-colors">
                        <svg id="sunIcon" class="w-5 h-5 hidden" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="1.8" d="M12 3v1m0 16v1m9-9h-1M4 12H3m15.364 6.364l-.707-.707M6.343 6.343l-.707-.707m12.728 0l-.707.707M6.343 17.657l-.707.707M16 12a4 4 0 11-8 0 4 4 0 018 0z"></path>
                        </svg>
                        <svg id="moonIcon" class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="1.8" d="M20.354 15.354A9 9 0 018.646 3.646 9.003 9.003 0 0012 21a9.003 9.003 0 008.354-5.646z"></path>
                        </svg>
                    </button>
                </div>
            </header>

            <!-- 新建日记 & 思维导图 快捷切换栏 -->
            <div class="px-4 pb-3 flex items-center gap-2 flex-shrink-0">
                <button id="newDiaryBtn" class="flex-1 flex items-center justify-center gap-1.5 px-3 py-2 rounded-xl bg-ink-800 text-paper-50 hover:bg-ink-900 dark:bg-warm-400 dark:text-zinc-900 dark:hover:bg-warm-500 text-sm font-medium shadow-sm transition-all active:scale-95">
                    <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 4v16m8-8H4"></path>
                    </svg>
                    <span>写新日记</span>
                </button>
                <button id="openMindmapSidebarBtn" class="flex items-center justify-center gap-1.5 px-3 py-2 rounded-xl bg-paper-100 dark:bg-zinc-800 hover:bg-paper-200 dark:hover:bg-zinc-700 text-ink-800 dark:text-zinc-200 text-sm font-medium transition-all active:scale-95">
                    <svg class="w-4 h-4 text-warm-500 dark:text-warm-400" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M7 12h4m0 0V7a2 2 0 012-2h3m-5 7v5a2 2 0 002 2h3M7 12a2 2 0 11-4 0 2 2 0 014 0zm11-7a2 2 0 110 4 2 2 0 010-4zm0 10a2 2 0 110 4 2 2 0 010-4z"></path>
                    </svg>
                    <span>思维导图</span>
                </button>
            </div>

            <!-- 搜索栏与心情筛选区 -->
            <div class="px-4 pb-3 space-y-2.5 flex-shrink-0 border-b border-paper-200/70 dark:border-zinc-800/80">
                <div class="relative">
                    <svg class="w-4 h-4 absolute left-3 top-1/2 -translate-y-1/2 text-zinc-400" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M21 21l-6-6m2-5a7 7 0 11-14 0 7 7 0 0114 0z"></path>
                    </svg>
                    <input type="text" id="searchInput" placeholder="搜索标题、正文或标签..." 
                           class="w-full pl-9 pr-8 py-2 text-sm rounded-xl bg-paper-100/80 dark:bg-zinc-800/70 border border-transparent focus:border-warm-400/50 focus:bg-white dark:focus:bg-zinc-800 outline-none transition-all placeholder-zinc-400">
                    <button id="clearSearchBtn" class="hidden absolute right-2.5 top-1/2 -translate-y-1/2 text-zinc-400 hover:text-zinc-600 dark:hover:text-zinc-200">
                        <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M6 18L18 6M6 6l12 12"></path>
                        </svg>
                    </button>
                </div>

                <!-- 心情快捷筛选 -->
                <div id="moodFilterContainer" class="flex items-center gap-1.5 overflow-x-auto pb-1 no-scrollbar"></div>
            </div>

            <!-- 日记卡片列表 -->
            <div id="diaryList" class="flex-1 overflow-y-auto px-3.5 py-3 space-y-2.5"></div>
        </aside>

        <!-- 右侧主编辑/阅读区 -->
        <main id="editorPanel" class="hidden md:flex flex-1 flex-col h-full bg-white dark:bg-[#161618] relative transition-all duration-300 z-20">
            
            <!-- 编辑器顶部工具栏 -->
            <div class="px-4 md:px-8 py-3.5 border-b border-paper-200/60 dark:border-zinc-800/80 flex items-center justify-between flex-shrink-0 gap-2">
                <div class="flex items-center gap-2 min-w-0">
                    <button id="mobileBackBtn" class="md:hidden p-2 -ml-2 rounded-xl text-zinc-500 hover:bg-paper-100 dark:hover:bg-zinc-800 transition-colors">
                        <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 19l-7-7 7-7"></path>
                        </svg>
                    </button>
                    <span id="saveStatus" class="text-xs text-zinc-400 dark:text-zinc-500 flex items-center gap-1.5 whitespace-nowrap">
                        <span class="w-1.5 h-1.5 rounded-full bg-emerald-400"></span>
                        <span>已保存</span>
                    </span>
                </div>

                <!-- 附件工具栏：插入图片、录音/上传音频、导出TXT、删除 -->
                <div class="flex items-center gap-1 md:gap-1.5">
                    <span id="wordCountDisplay" class="hidden sm:inline text-xs text-zinc-400 dark:text-zinc-500 mr-1.5 font-mono">0 字</span>
                    
                    <!-- 插入图片 -->
                    <input type="file" id="imageUploadInput" accept="image/*" multiple class="hidden">
                    <button id="addImageBtn" title="插入图片" class="p-2 rounded-xl text-zinc-500 hover:text-warm-500 hover:bg-paper-100 dark:text-zinc-400 dark:hover:bg-zinc-800 dark:hover:text-warm-400 transition-colors flex items-center gap-1 text-xs font-medium">
                        <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="1.8" d="M4 16l4.586-4.586a2 2 0 012.828 0L16 16m-2-2l1.586-1.586a2 2 0 012.828 0L20 14m-6-6h.01M6 20h12a2 2 0 002-2V6a2 2 0 00-2-2H6a2 2 0 00-2 2v12a2 2 0 002 2z"></path>
                        </svg>
                        <span class="hidden lg:inline">图片</span>
                    </button>

                    <!-- 语音/音频菜单触发 -->
                    <div class="relative">
                        <button id="addAudioBtn" title="添加语音或音频" class="p-2 rounded-xl text-zinc-500 hover:text-warm-500 hover:bg-paper-100 dark:text-zinc-400 dark:hover:bg-zinc-800 dark:hover:text-warm-400 transition-colors flex items-center gap-1 text-xs font-medium">
                            <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="1.8" d="M19 11a7 7 0 01-7 7m0 0a7 7 0 01-7-7m7 7v4m0 0H8m4 0h4m-4-8a3 3 0 01-3-3V5a3 3 0 116 0v6a3 3 0 01-3 3z"></path>
                            </svg>
                            <span class="hidden lg:inline">声音</span>
                        </button>
                        <!-- 声音下拉选项 -->
                        <div id="audioDropdown" class="hidden absolute right-0 top-11 w-44 rounded-xl bg-white dark:bg-[#242429] shadow-xl border border-paper-200 dark:border-zinc-700 py-1.5 z-40 fade-in">
                            <button id="startRecordBtn" class="w-full px-3.5 py-2 text-left text-xs font-medium flex items-center gap-2 hover:bg-paper-100 dark:hover:bg-zinc-800 transition-colors">
                                <span class="w-2 h-2 rounded-full bg-rose-500"></span>
                                <span>实时麦克风录音</span>
                            </button>
                            <button id="uploadAudioTriggerBtn" class="w-full px-3.5 py-2 text-left text-xs font-medium flex items-center gap-2 hover:bg-paper-100 dark:hover:bg-zinc-800 transition-colors">
                                <svg class="w-3.5 h-3.5 text-zinc-400" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 16v1a3 3 0 003 3h10a3 3 0 003-3v-1m-4-8l-4-4m0 0L8 8m4-4v12"></path></svg>
                                <span>上传本地音频文件</span>
                            </button>
                        </div>
                        <input type="file" id="audioUploadInput" accept="audio/*" class="hidden">
                    </div>

                    <!-- 删除按钮 -->
                    <button id="deleteDiaryBtn" title="删除此篇日记" class="p-2 rounded-xl text-zinc-400 hover:text-rose-500 hover:bg-rose-50 dark:hover:bg-rose-500/10 transition-colors">
                        <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="1.8" d="M19 7l-.867 12.142A2 2 0 0116.138 21H7.862a2 2 0 01-1.995-1.858L5 7m5 4v6m4-6v6m1-10V4a1 1 0 00-1-1h-4a1 1 0 00-1 1v3M4 7h16"></path>
                        </svg>
                    </button>
                </div>
            </div>

            <!-- 录音状态实时提示条 (录音中显示) -->
            <div id="recordingBar" class="hidden px-6 py-2.5 bg-rose-50/90 dark:bg-rose-950/50 border-b border-rose-200 dark:border-rose-800/60 flex items-center justify-between flex-shrink-0 fade-in">
                <div class="flex items-center gap-3">
                    <span class="w-2.5 h-2.5 rounded-full bg-rose-500 animate-ping"></span>
                    <span class="text-xs font-medium text-rose-600 dark:text-rose-300">正在录音</span>
                    <span id="recordTimerDisplay" class="text-xs font-mono font-semibold text-rose-600 dark:text-rose-300">00:00</span>
                    <div class="flex items-center gap-1 h-5 ml-2">
                        <span class="w-1 bg-rose-400 rounded-full wave-bar" style="animation-delay: 0s;"></span>
                        <span class="w-1 bg-rose-400 rounded-full wave-bar" style="animation-delay: 0.15s;"></span>
                        <span class="w-1 bg-rose-400 rounded-full wave-bar" style="animation-delay: 0.3s;"></span>
                        <span class="w-1 bg-rose-400 rounded-full wave-bar" style="animation-delay: 0.45s;"></span>
                    </div>
                </div>
                <div class="flex items-center gap-2">
                    <button id="cancelRecordBtn" class="px-3 py-1 rounded-lg text-xs font-medium text-zinc-600 dark:text-zinc-300 hover:bg-white/60 dark:hover:bg-zinc-800 transition-colors">取消</button>
                    <button id="stopRecordBtn" class="px-3 py-1 rounded-lg text-xs font-medium bg-rose-500 hover:bg-rose-600 text-white shadow-sm transition-colors">停止并保存</button>
                </div>
            </div>

            <!-- 空状态提示 -->
            <div id="emptyEditorState" class="hidden flex-1 flex flex-col items-center justify-center p-8 text-center text-zinc-400 dark:text-zinc-600">
                <div class="w-16 h-16 mb-4 rounded-2xl bg-paper-100 dark:bg-zinc-800/50 flex items-center justify-center">
                    <svg class="w-8 h-8 opacity-60" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="1.5" d="M11 5H6a2 2 0 00-2 2v11a2 2 0 002 2h11a2 2 0 002-2v-5m-1.414-9.414a2 2 0 112.828 2.828L11.828 15H9v-2.828l8.586-8.586z"></path>
                    </svg>
                </div>
                <p class="font-serif text-lg text-ink-700 dark:text-zinc-300 mb-1">拾起一段时光</p>
                <p class="text-sm mb-5">在左侧选择一篇日记查看，或开始写下今天的故事</p>
                <button id="emptyNewBtn" class="px-5 py-2.5 rounded-xl bg-warm-400 text-white hover:bg-warm-500 text-sm font-medium shadow-sm transition-all active:scale-95">
                    写新日记
                </button>
            </div>

            <!-- 日记编辑表单容器 -->
            <div id="editorFormContainer" class="flex-1 overflow-y-auto px-5 md:px-10 lg:px-16 py-6 md:py-9">
                <div class="max-w-3xl mx-auto space-y-5">
                    
                    <!-- 元信息栏：日期、心情、天气 -->
                    <div class="flex flex-wrap items-center gap-3 md:gap-4 text-sm">
                        <div class="flex items-center gap-1.5 px-3 py-1.5 rounded-xl bg-paper-50/90 dark:bg-zinc-800/60 border border-paper-200/80 dark:border-zinc-700/50">
                            <input type="date" id="diaryDateInput" class="bg-transparent outline-none text-ink-700 dark:text-zinc-200 font-medium text-xs md:text-sm cursor-pointer">
                        </div>

                        <div class="flex items-center gap-1" id="moodPicker"></div>
                        <div class="hidden sm:block w-px h-4 bg-paper-200 dark:bg-zinc-700"></div>
                        <div class="flex items-center gap-1" id="weatherPicker"></div>
                    </div>

                    <!-- 标题输入 -->
                    <div>
                        <input type="text" id="diaryTitleInput" placeholder="给今天起个标题..." 
                               class="w-full text-2xl md:text-3xl font-serif font-bold bg-transparent outline-none placeholder-zinc-300 dark:placeholder-zinc-600 text-ink-900 dark:text-zinc-100">
                    </div>

                    <!-- 标签管理区 -->
                    <div class="flex flex-wrap items-center gap-2">
                        <div id="tagsContainer" class="flex flex-wrap items-center gap-1.5"></div>
                        <input type="text" id="tagInput" placeholder="+ 添加标签 (回车确认)" 
                               class="text-xs px-2.5 py-1 rounded-lg bg-paper-50/80 dark:bg-zinc-800/60 border border-dashed border-paper-300 dark:border-zinc-700 outline-none focus:border-warm-400 text-ink-700 dark:text-zinc-300 placeholder-zinc-400 w-36 transition-all">
                    </div>

                    <hr class="border-paper-200/60 dark:border-zinc-800/80">

                    <!-- 正文编辑区 -->
                    <div>
                        <textarea id="diaryContentInput" placeholder="今天发生了什么？此刻的心情如何？在这里自由书写吧..." 
                                  class="w-full min-h-[280px] bg-transparent outline-none resize-none text-base md:text-[17px] leading-relaxed font-serif text-ink-700 dark:text-zinc-300 placeholder-zinc-300 dark:placeholder-zinc-600"></textarea>
                    </div>

                    <!-- 音频附件展示区 -->
                    <div id="diaryAudiosSection" class="hidden space-y-2.5 pt-2">
                        <div class="flex items-center gap-1.5 text-xs font-medium text-zinc-400 dark:text-zinc-500">
                            <svg class="w-3.5 h-3.5" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 11a7 7 0 01-7 7m0 0a7 7 0 01-7-7m7 7v4m0 0H8m4 0h4m-4-8a3 3 0 01-3-3V5a3 3 0 116 0v6a3 3 0 01-3 3z"></path></svg>
                            <span>声音记录</span>
                        </div>
                        <div id="diaryAudiosList" class="space-y-2"></div>
                    </div>

                    <!-- 图片附件画廊展示区 -->
                    <div id="diaryImagesSection" class="hidden space-y-2.5 pt-2 pb-8">
                        <div class="flex items-center gap-1.5 text-xs font-medium text-zinc-400 dark:text-zinc-500">
                            <svg class="w-3.5 h-3.5" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 16l4.586-4.586a2 2 0 012.828 0L16 16m-2-2l1.586-1.586a2 2 0 012.828 0L20 14m-6-6h.01M6 20h12a2 2 0 002-2V6a2 2 0 00-2-2H6a2 2 0 00-2 2v12a2 2 0 002 2z"></path></svg>
                            <span>图片附件</span>
                        </div>
                        <div id="diaryImagesGrid" class="grid grid-cols-2 sm:grid-cols-3 md:grid-cols-4 gap-3"></div>
                    </div>
                </div>
            </div>
        </main>

        <!-- ==================== 全屏思维导图工作台 ==================== -->
        <section id="mindmapPanel" class="hidden fixed inset-0 z-40 flex flex-col bg-paper-50 dark:bg-[#161618] fade-in">
            <!-- 思维导图顶部栏 -->
            <header class="px-4 md:px-6 py-3 border-b border-paper-200 dark:border-zinc-800 bg-white/90 dark:bg-[#1E1E22]/90 backdrop-blur-md flex items-center justify-between gap-2 flex-shrink-0">
                <div class="flex items-center gap-3 min-w-0">
                    <button id="closeMindmapBtn" class="flex items-center gap-1.5 px-3 py-1.5 rounded-xl bg-paper-100 dark:bg-zinc-800 hover:bg-paper-200 dark:hover:bg-zinc-700 text-xs font-medium transition-colors">
                        <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 19l-7-7 7-7"></path></svg>
                        <span>返回日记</span>
                    </button>
                    <div class="h-4 w-px bg-paper-200 dark:bg-zinc-700"></div>
                    <!-- 导图选择器 -->
                    <select id="mindmapSelect" class="text-xs md:text-sm font-serif font-bold bg-transparent outline-none cursor-pointer text-ink-800 dark:text-zinc-100 max-w-[180px] truncate"></select>
                    <button id="newMindmapBtn" title="新建思维导图" class="p-1.5 rounded-lg bg-warm-400/15 text-warm-500 hover:bg-warm-400/25 transition-colors">
                        <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 4v16m8-8H4"></path></svg>
                    </button>
                    <button id="deleteMindmapBtn" title="删除当前导图" class="p-1.5 rounded-lg text-zinc-400 hover:text-rose-500 hover:bg-rose-50 dark:hover:bg-rose-500/10 transition-colors">
                        <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 7l-.867 12.142A2 2 0 0116.138 21H7.862a2 2 0 01-1.995-1.858L5 7m5 4v6m4-6v6m1-10V4a1 1 0 00-1-1h-4a1 1 0 00-1 1v3M4 7h16"></path></svg>
                    </button>
                </div>

                <!-- 导图工具与导出 -->
                <div class="flex items-center gap-1.5">
                    <div class="hidden sm:flex items-center bg-paper-100 dark:bg-zinc-800 rounded-xl p-0.5 text-xs">
                        <button id="mmZoomOutBtn" title="缩小" class="px-2 py-1 rounded-lg hover:bg-white dark:hover:bg-zinc-700">-</button>
                        <span id="mmZoomLabel" class="px-2 font-mono text-[11px] text-zinc-500">100%</span>
                        <button id="mmZoomInBtn" title="放大" class="px-2 py-1 rounded-lg hover:bg-white dark:hover:bg-zinc-700">+</button>
                    </div>
                    <button id="mmResetViewBtn" title="居中复位" class="px-2.5 py-1.5 rounded-xl bg-paper-100 dark:bg-zinc-800 hover:bg-paper-200 dark:hover:bg-zinc-700 text-xs font-medium transition-colors">居中</button>
                    <button id="mmExportMdBtn" title="导出大纲 Markdown" class="px-2.5 py-1.5 rounded-xl bg-paper-100 dark:bg-zinc-800 hover:bg-paper-200 dark:hover:bg-zinc-700 text-xs font-medium transition-colors">大纲 MD</button>
                    <button id="mmExportJsonBtn" title="导出 JSON" class="px-2.5 py-1.5 rounded-xl bg-ink-800 text-paper-50 dark:bg-warm-400 dark:text-zinc-900 text-xs font-medium transition-colors">导出 JSON</button>
                </div>
            </header>

            <!-- 导图主体：画布 + 右侧节点属性面板 -->
            <div class="flex-1 flex overflow-hidden relative">
                <!-- 可拖拽缩放的画布视口 -->
                <div id="mmViewport" class="flex-1 overflow-hidden relative mindmap-grid cursor-grab active:cursor-grabbing select-none">
                    <div id="mmTransformLayer" class="absolute top-0 left-0 origin-top-left" style="transform: translate(80px, 240px) scale(1);">
                        <svg id="mmSvgLines" class="overflow-visible pointer-events-none absolute top-0 left-0" width="1" height="1"></svg>
                        <div id="mmNodesLayer" class="relative"></div>
                    </div>

                    <!-- 底部快捷操作浮条 -->
                    <div class="absolute bottom-4 left-1/2 -translate-x-1/2 flex items-center gap-1.5 px-3 py-2 rounded-2xl bg-white/95 dark:bg-[#222226]/95 shadow-lg border border-paper-200 dark:border-zinc-700 text-xs">
                        <button id="mmQuickAddChildBtn" class="px-2.5 py-1.5 rounded-xl bg-warm-400 text-white hover:bg-warm-500 font-medium transition-colors">+ 子节点</button>
                        <button id="mmQuickAddSiblingBtn" class="px-2.5 py-1.5 rounded-xl bg-paper-100 dark:bg-zinc-800 hover:bg-paper-200 dark:hover:bg-zinc-700 font-medium transition-colors">+ 同级</button>
                        <button id="mmQuickDeleteNodeBtn" class="px-2.5 py-1.5 rounded-xl text-rose-500 hover:bg-rose-50 dark:hover:bg-rose-500/10 font-medium transition-colors">删除节点</button>
                    </div>
                </div>

                <!-- 右侧节点编辑侧栏 -->
                <aside class="hidden lg:flex w-64 flex-col border-l border-paper-200 dark:border-zinc-800 bg-white/90 dark:bg-[#1E1E22]/90 p-4 space-y-4 flex-shrink-0">
                    <h4 class="font-serif font-bold text-sm">节点属性</h4>
                    <div class="space-y-1.5">
                        <label class="text-[11px] text-zinc-500">节点文字</label>
                        <textarea id="mmNodeTextInput" rows="3" placeholder="点击左侧节点进行编辑..." class="w-full p-2.5 rounded-xl text-xs bg-paper-50 dark:bg-zinc-800 border border-paper-200 dark:border-zinc-700 outline-none focus:border-warm-400 resize-none"></textarea>
                    </div>
                    <div class="space-y-1.5">
                        <label class="text-[11px] text-zinc-500">节点颜色</label>
                        <div id="mmColorPalette" class="flex flex-wrap gap-2"></div>
                    </div>
                    <div class="space-y-1.5 pt-2 border-t border-paper-200/70 dark:border-zinc-800">
                        <label class="text-[11px] text-zinc-500">导图标题</label>
                        <input id="mmTitleInput" type="text" class="w-full px-2.5 py-1.5 rounded-xl text-xs bg-paper-50 dark:bg-zinc-800 border border-paper-200 dark:border-zinc-700 outline-none focus:border-warm-400">
                    </div>
                    <div class="text-[11px] text-zinc-400 leading-relaxed pt-2">
                        <p>💡 小贴士：</p>
                        <p>• 拖拽空白画布可自由平移</p>
                        <p>• 滚轮可缩放画布</p>
                        <p>• 双击节点可直接修改文字</p>
                    </div>
                </aside>
            </div>
        </section>
    </div>

    <!-- ==================== 模态框 (Modal) ==================== -->

    <!-- 数据备份与导出弹窗 (含 TXT 导出) -->
    <div id="dataModal" class="hidden fixed inset-0 z-50 flex items-center justify-center p-4 bg-black/40 backdrop-blur-xs fade-in">
        <div class="w-full max-w-sm rounded-2xl bg-white dark:bg-[#222226] shadow-2xl border border-paper-200 dark:border-zinc-700 overflow-hidden">
            <div class="px-6 py-4 border-b border-paper-200/70 dark:border-zinc-800 flex items-center justify-between">
                <h3 class="font-serif font-bold text-lg">数据导出与备份</h3>
                <button id="closeDataModalBtn" class="text-zinc-400 hover:text-zinc-600 dark:hover:text-zinc-200 p-1">
                    <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M6 18L18 6M6 6l12 12"></path></svg>
                </button>
            </div>
            <div class="p-5 space-y-2.5">
                <p class="text-xs text-zinc-500 dark:text-zinc-400 mb-2 leading-relaxed">文字与导图保存在 localStorage，图片与音频安全保存在浏览器 IndexedDB 中。</p>
                
                <!-- 新增：TXT 导出 -->
                <button id="exportCurrentTxtBtn" class="w-full flex items-center justify-between px-4 py-2.5 rounded-xl bg-paper-50 dark:bg-zinc-800 hover:bg-paper-100 dark:hover:bg-zinc-700 transition-colors text-sm font-medium">
                    <span class="flex items-center gap-2.5"><span>📄</span> 导出当前日记为 TXT</span>
                    <span class="text-xs text-zinc-400">单篇纯文本</span>
                </button>
                <button id="exportAllTxtBtn" class="w-full flex items-center justify-between px-4 py-2.5 rounded-xl bg-paper-50 dark:bg-zinc-800 hover:bg-paper-100 dark:hover:bg-zinc-700 transition-colors text-sm font-medium">
                    <span class="flex items-center gap-2.5"><span>📚</span> 导出全部日记为 TXT</span>
                    <span class="text-xs text-zinc-400">合集纯文本</span>
                </button>

                <hr class="border-paper-200/70 dark:border-zinc-800 my-1">

                <button id="exportMdBtn" class="w-full flex items-center justify-between px-4 py-2.5 rounded-xl bg-paper-50 dark:bg-zinc-800 hover:bg-paper-100 dark:hover:bg-zinc-700 transition-colors text-sm font-medium">
                    <span class="flex items-center gap-2.5"><span>📝</span> 导出为 Markdown 文档</span>
                    <span class="text-xs text-zinc-400">便于阅读</span>
                </button>

                <button id="exportJsonBtn" class="w-full flex items-center justify-between px-4 py-2.5 rounded-xl bg-paper-50 dark:bg-zinc-800 hover:bg-paper-100 dark:hover:bg-zinc-700 transition-colors text-sm font-medium">
                    <span class="flex items-center gap-2.5"><span>📦</span> 导出为 JSON 备份</span>
                    <span class="text-xs text-zinc-400">可恢复</span>
                </button>

                <div class="relative pt-1">
                    <input type="file" id="importJsonInput" accept=".json" class="hidden">
                    <button id="triggerImportBtn" class="w-full flex items-center justify-between px-4 py-2.5 rounded-xl border border-dashed border-paper-300 dark:border-zinc-600 hover:border-warm-400 hover:bg-warm-400/5 transition-colors text-sm font-medium">
                        <span class="flex items-center gap-2.5"><span>📥</span> 从 JSON 文件恢复</span>
                        <span class="text-xs text-warm-500 dark:text-warm-400">合并导入</span>
                    </button>
                </div>
            </div>
        </div>
    </div>

    <!-- 自定义壁纸与外观设置弹窗 -->
    <div id="wallpaperModal" class="hidden fixed inset-0 z-50 flex items-center justify-center p-4 bg-black/40 backdrop-blur-xs fade-in">
        <div class="w-full max-w-md rounded-2xl bg-white dark:bg-[#222226] shadow-2xl border border-paper-200 dark:border-zinc-700 overflow-hidden">
            <div class="px-6 py-4 border-b border-paper-200/70 dark:border-zinc-800 flex items-center justify-between">
                <h3 class="font-serif font-bold text-lg">自定义壁纸与外观</h3>
                <button id="closeWallpaperModalBtn" class="text-zinc-400 hover:text-zinc-600 dark:hover:text-zinc-200 p-1">
                    <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M6 18L18 6M6 6l12 12"></path></svg>
                </button>
            </div>
            <div class="p-6 space-y-5">
                <!-- 上传本地图片 -->
                <div class="flex items-center gap-3">
                    <input type="file" id="wallpaperUploadInput" accept="image/*" class="hidden">
                    <button id="uploadWallpaperBtn" class="flex-1 py-2.5 px-4 rounded-xl bg-warm-400 hover:bg-warm-500 text-white text-sm font-medium shadow-sm transition-colors">
                        上传本地图片作为壁纸
                    </button>
                    <button id="resetWallpaperBtn" class="py-2.5 px-4 rounded-xl bg-paper-100 dark:bg-zinc-800 hover:bg-paper-200 dark:hover:bg-zinc-700 text-sm font-medium transition-colors">
                        恢复默认
                    </button>
                </div>

                <!-- 预设柔和壁纸 -->
                <div class="space-y-2">
                    <label class="text-xs font-medium text-zinc-500 dark:text-zinc-400">内置柔和渐变预设</label>
                    <div id="wallpaperPresetsGrid" class="grid grid-cols-4 gap-2.5"></div>
                </div>

                <!-- 透明度与模糊度滑块 -->
                <div class="space-y-3 pt-2 border-t border-paper-200/70 dark:border-zinc-800">
                    <div class="space-y-1">
                        <div class="flex justify-between text-xs text-zinc-500">
                            <span>卡片不透明度（文字清晰度）</span>
                            <span id="glassOpacityVal">78%</span>
                        </div>
                        <input id="glassOpacitySlider" type="range" min="35" max="98" value="78" class="w-full accent-warm-400 cursor-pointer">
                    </div>
                    <div class="space-y-1">
                        <div class="flex justify-between text-xs text-zinc-500">
                            <span>背景毛玻璃模糊度</span>
                            <span id="glassBlurVal">14px</span>
                        </div>
                        <input id="glassBlurSlider" type="range" min="0" max="28" value="14" class="w-full accent-warm-400 cursor-pointer">
                    </div>
                </div>
            </div>
        </div>
    </div>

    <!-- 自定义删除确认弹窗 -->
    <div id="deleteConfirmModal" class="hidden fixed inset-0 z-50 flex items-center justify-center p-4 bg-black/40 backdrop-blur-xs fade-in">
        <div class="w-full max-w-xs rounded-2xl bg-white dark:bg-[#222226] shadow-2xl border border-paper-200 dark:border-zinc-700 p-6 text-center">
            <div class="w-12 h-12 mx-auto mb-3 rounded-full bg-rose-50 dark:bg-rose-500/15 text-rose-500 flex items-center justify-center">
                <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 7l-.867 12.142A2 2 0 0116.138 21H7.862a2 2 0 01-1.995-1.858L5 7m5 4v6m4-6v6m1-10V4a1 1 0 00-1-1h-4a1 1 0 00-1 1v3M4 7h16"></path></svg>
            </div>
            <h3 class="font-serif font-bold text-lg mb-1">确定删除吗？</h3>
            <p class="text-xs text-zinc-500 dark:text-zinc-400 mb-5">删除后无法恢复，这段记录将永久消失。</p>
            <div class="flex items-center gap-2.5">
                <button id="cancelDeleteBtn" class="flex-1 py-2.5 rounded-xl bg-paper-100 dark:bg-zinc-800 hover:bg-paper-200 dark:hover:bg-zinc-700 text-sm font-medium transition-colors">取消</button>
                <button id="confirmDeleteBtn" class="flex-1 py-2.5 rounded-xl bg-rose-500 hover:bg-rose-600 text-white text-sm font-medium shadow-sm transition-colors">确认删除</button>
            </div>
        </div>
    </div>

    <!-- 图片灯箱放大预览 (Lightbox) -->
    <div id="lightboxModal" class="hidden fixed inset-0 z-[60] flex items-center justify-center p-4 bg-black/85 backdrop-blur-sm fade-in">
        <button id="closeLightboxBtn" class="absolute top-5 right-5 p-2.5 rounded-full bg-white/10 hover:bg-white/20 text-white transition-colors">
            <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M6 18L18 6M6 6l12 12"></path></svg>
        </button>
        <img id="lightboxImage" src="" alt="图片预览" class="max-w-[92vw] max-h-[88vh] rounded-xl shadow-2xl object-contain">
    </div>

    <!-- 全局 Toast 轻提示 -->
    <div id="toast" class="fixed bottom-6 left-1/2 -translate-x-1/2 z-[70] px-4 py-2.5 rounded-xl bg-ink-800 dark:bg-zinc-100 text-paper-50 dark:text-zinc-900 text-sm font-medium shadow-lg opacity-0 pointer-events-none transition-all duration-300 translate-y-2 whitespace-nowrap">
        提示信息
    </div>

    <!-- ==================== JavaScript 逻辑 ==================== -->
    <script>
        (function() {
            // 存储键名常量
            const STORAGE_KEY_DIARIES = 'shiguang_diaries_v1';
            const STORAGE_KEY_THEME = 'shiguang_theme_v1';
            const STORAGE_KEY_WALLPAPER = 'shiguang_wallpaper_v1';
            const STORAGE_KEY_MINDMAPS = 'shiguang_mindmaps_v1';

            // IndexedDB 配置 (用于存储图片和音频等大附件，彻底突破 localStorage 5MB 限制)
            const IDB_NAME = 'ShiguangMediaDB';
            const IDB_VERSION = 1;
            const IDB_STORE = 'attachments';
            let mediaDB = null;

            function openMediaDB() {
                return new Promise((resolve) => {
                    if (!window.indexedDB) {
                        resolve(null);
                        return;
                    }
                    const req = indexedDB.open(IDB_NAME, IDB_VERSION);
                    req.onupgradeneeded = (e) => {
                        const db = e.target.result;
                        if (!db.objectStoreNames.contains(IDB_STORE)) {
                            db.createObjectStore(IDB_STORE, { keyPath: 'id' });
                        }
                    };
                    req.onsuccess = (e) => {
                        mediaDB = e.target.result;
                        resolve(mediaDB);
                    };
                    req.onerror = () => resolve(null);
                });
            }

            function saveMediaItem(item) {
                return new Promise((resolve, reject) => {
                    if (!mediaDB) return resolve(false);
                    const tx = mediaDB.transaction(IDB_STORE, 'readwrite');
                    tx.objectStore(IDB_STORE).put(item);
                    tx.oncomplete = () => resolve(true);
                    tx.onerror = (e) => reject(e);
                });
            }

            function getMediaItem(id) {
                return new Promise((resolve) => {
                    if (!mediaDB) return resolve(null);
                    const tx = mediaDB.transaction(IDB_STORE, 'readonly');
                    const req = tx.objectStore(IDB_STORE).get(id);
                    req.onsuccess = () => resolve(req.result || null);
                    req.onerror = () => resolve(null);
                });
            }

            function deleteMediaItem(id) {
                return new Promise((resolve) => {
                    if (!mediaDB) return resolve(false);
                    const tx = mediaDB.transaction(IDB_STORE, 'readwrite');
                    tx.objectStore(IDB_STORE).delete(id);
                    tx.oncomplete = () => resolve(true);
                    tx.onerror = () => resolve(false);
                });
            }

            // 心情与天气配置
            const MOODS = [
                { id: 'happy', icon: '😊', label: '开心' },
                { id: 'calm', icon: '🌿', label: '平静' },
                { id: 'excited', icon: '✨', label: '兴奋' },
                { id: 'thinking', icon: '🤔', label: '思考' },
                { id: 'tired', icon: '😮‍💨', label: '疲惫' },
                { id: 'sad', icon: '🌧️', label: '难过' }
            ];
            const WEATHERS = [
                { id: 'sunny', icon: '☀️', label: '晴' },
                { id: 'cloudy', icon: '⛅', label: '多云' },
                { id: 'rainy', icon: '🌧️', label: '雨' },
                { id: 'windy', icon: '🍃', label: '风' },
                { id: 'snowy', icon: '❄️', label: '雪' }
            ];

            // 内置柔和渐变壁纸预设
            const WALLPAPER_PRESETS = [
                { id: 'preset-sunset', name: '暖阳余晖', css: 'linear-gradient(135deg, #f6d365 0%, #fda085 100%)' },
                { id: 'preset-forest', name: '晨雾森林', css: 'linear-gradient(135deg, #d4fc79 0%, #96e6a1 100%)' },
                { id: 'preset-sky', name: '晴空微风', css: 'linear-gradient(135deg, #a1c4fd 0%, #c2e9fb 100%)' },
                { id: 'preset-lavender', name: '暮光薰衣草', css: 'linear-gradient(135deg, #e0c3fc 0%, #8ec5fc 100%)' }
            ];

            // 思维导图节点颜色预设
            const MM_COLORS = ['#D98E54', '#4A453E', '#5B8E7D', '#6C8EAD', '#B56576', '#9A8C98'];

            // 默认示例日记
            const DEFAULT_DIARIES = [
                {
                    id: 'sample-1',
                    date: getTodayString(),
                    title: '冬日傍晚的一杯热拿铁',
                    content: '今天下午难得没有急着赶工作，而是早早收工去街角那家小咖啡馆坐了一会儿。\n\n窗外起风了，落日把街边的树影拉得很长。店里放着轻柔的爵士乐，我捧着温热的拿铁，忽然觉得生活其实不需要时刻紧绷。慢下来看一会儿窗外的行人，也是一种很棒的充电方式。\n\n明天继续保持好心情，加油。',
                    mood: 'calm',
                    weather: 'sunny',
                    tags: ['日常', '咖啡', '慢生活'],
                    images: [],
                    audios: [],
                    updatedAt: Date.now()
                },
                {
                    id: 'sample-2',
                    date: getOffsetDateString(-2),
                    title: '读完一本好书的夜晚',
                    content: '终于把床头那本放了很久的小说看完了。\n\n合上书页的时候心里有种说不出的满足感，好像跟着书里的人物也走了一段长长的旅程。最好的阅读体验，大概就是在某个安静的夜晚，忘记时间，也忘记周遭的喧嚣。\n\n周末打算去图书馆再借两本散文集来看看。',
                    mood: 'happy',
                    weather: 'cloudy',
                    tags: ['阅读', '感悟'],
                    images: [],
                    audios: [],
                    updatedAt: Date.now() - 86400000 * 2
                }
            ];

            // 默认示例思维导图
            const DEFAULT_MINDMAPS = [
                {
                    id: 'mm-sample-1',
                    title: '本周生活灵感规划',
                    updatedAt: Date.now(),
                    root: {
                        id: 'node-root',
                        text: '本周生活灵感',
                        color: '#D98E54',
                        children: [
                            {
                                id: 'node-1',
                                text: '阅读与学习',
                                color: '#5B8E7D',
                                children: [
                                    { id: 'node-1-1', text: '每天睡前阅读 30 分钟', color: '#5B8E7D', children: [] },
                                    { id: 'node-1-2', text: '整理读书笔记', color: '#5B8E7D', children: [] }
                                ]
                            },
                            {
                                id: 'node-2',
                                text: '健康与放松',
                                color: '#6C8EAD',
                                children: [
                                    { id: 'node-2-1', text: '傍晚散步看日落', color: '#6C8EAD', children: [] },
                                    { id: 'node-2-2', text: '尝试手冲咖啡', color: '#6C8EAD', children: [] }
                                ]
                            }
                        ]
                    }
                }
            ];

            // 应用全局状态
            let state = {
                diaries: [],
                activeId: null,
                searchQuery: '',
                filterMood: 'all',
                saveTimer: null,
                objectUrls: [], // 用于及时释放音频 Blob URL

                // 录音状态
                mediaRecorder: null,
                recordChunks: [],
                recordStartTime: 0,
                recordTimerInterval: null,
                recordStream: null,
                isCancelingRecord: false,

                // 壁纸状态
                wallpaper: { type: 'none', value: '', opacity: 78, blur: 14 },

                // 思维导图状态
                mindmaps: [],
                activeMindmapId: null,
                selectedNodeId: null,
                mmTransform: { x: 80, y: 240, scale: 1 },
                mmDragging: false,
                mmDragStart: { x: 0, y: 0 }
            };

            // DOM 元素引用
            const els = {
                wallpaperLayer: document.getElementById('wallpaperLayer'),
                diaryList: document.getElementById('diaryList'),
                diaryCountText: document.getElementById('diaryCountText'),
                searchInput: document.getElementById('searchInput'),
                clearSearchBtn: document.getElementById('clearSearchBtn'),
                moodFilterContainer: document.getElementById('moodFilterContainer'),
                newDiaryBtn: document.getElementById('newDiaryBtn'),
                emptyNewBtn: document.getElementById('emptyNewBtn'),
                themeToggleBtn: document.getElementById('themeToggleBtn'),
                sunIcon: document.getElementById('sunIcon'),
                moonIcon: document.getElementById('moonIcon'),
                toggleMindmapBtn: document.getElementById('toggleMindmapBtn'),
                openMindmapSidebarBtn: document.getElementById('openMindmapSidebarBtn'),

                // 编辑器
                sidebar: document.getElementById('sidebar'),
                editorPanel: document.getElementById('editorPanel'),
                mobileBackBtn: document.getElementById('mobileBackBtn'),
                emptyEditorState: document.getElementById('emptyEditorState'),
                editorFormContainer: document.getElementById('editorFormContainer'),
                saveStatus: document.getElementById('saveStatus'),
                wordCountDisplay: document.getElementById('wordCountDisplay'),
                deleteDiaryBtn: document.getElementById('deleteDiaryBtn'),
                diaryDateInput: document.getElementById('diaryDateInput'),
                moodPicker: document.getElementById('moodPicker'),
                weatherPicker: document.getElementById('weatherPicker'),
                diaryTitleInput: document.getElementById('diaryTitleInput'),
                tagsContainer: document.getElementById('tagsContainer'),
                tagInput: document.getElementById('tagInput'),
                diaryContentInput: document.getElementById('diaryContentInput'),

                // 图片与音频附件
                addImageBtn: document.getElementById('addImageBtn'),
                imageUploadInput: document.getElementById('imageUploadInput'),
                addAudioBtn: document.getElementById('addAudioBtn'),
                audioDropdown: document.getElementById('audioDropdown'),
                startRecordBtn: document.getElementById('startRecordBtn'),
                uploadAudioTriggerBtn: document.getElementById('uploadAudioTriggerBtn'),
                audioUploadInput: document.getElementById('audioUploadInput'),
                recordingBar: document.getElementById('recordingBar'),
                recordTimerDisplay: document.getElementById('recordTimerDisplay'),
                cancelRecordBtn: document.getElementById('cancelRecordBtn'),
                stopRecordBtn: document.getElementById('stopRecordBtn'),
                diaryAudiosSection: document.getElementById('diaryAudiosSection'),
                diaryAudiosList: document.getElementById('diaryAudiosList'),
                diaryImagesSection: document.getElementById('diaryImagesSection'),
                diaryImagesGrid: document.getElementById('diaryImagesGrid'),

                // 灯箱
                lightboxModal: document.getElementById('lightboxModal'),
                lightboxImage: document.getElementById('lightboxImage'),
                closeLightboxBtn: document.getElementById('closeLightboxBtn'),

                // 壁纸弹窗
                wallpaperBtn: document.getElementById('wallpaperBtn'),
                wallpaperModal: document.getElementById('wallpaperModal'),
                closeWallpaperModalBtn: document.getElementById('closeWallpaperModalBtn'),
                uploadWallpaperBtn: document.getElementById('uploadWallpaperBtn'),
                wallpaperUploadInput: document.getElementById('wallpaperUploadInput'),
                resetWallpaperBtn: document.getElementById('resetWallpaperBtn'),
                wallpaperPresetsGrid: document.getElementById('wallpaperPresetsGrid'),
                glassOpacitySlider: document.getElementById('glassOpacitySlider'),
                glassOpacityVal: document.getElementById('glassOpacityVal'),
                glassBlurSlider: document.getElementById('glassBlurSlider'),
                glassBlurVal: document.getElementById('glassBlurVal'),

                // 数据导出弹窗
                dataMenuBtn: document.getElementById('dataMenuBtn'),
                dataModal: document.getElementById('dataModal'),
                closeDataModalBtn: document.getElementById('closeDataModalBtn'),
                exportCurrentTxtBtn: document.getElementById('exportCurrentTxtBtn'),
                exportAllTxtBtn: document.getElementById('exportAllTxtBtn'),
                exportJsonBtn: document.getElementById('exportJsonBtn'),
                exportMdBtn: document.getElementById('exportMdBtn'),
                triggerImportBtn: document.getElementById('triggerImportBtn'),
                importJsonInput: document.getElementById('importJsonInput'),

                // 删除确认弹窗
                deleteConfirmModal: document.getElementById('deleteConfirmModal'),
                cancelDeleteBtn: document.getElementById('cancelDeleteBtn'),
                confirmDeleteBtn: document.getElementById('confirmDeleteBtn'),

                // 思维导图
                mindmapPanel: document.getElementById('mindmapPanel'),
                closeMindmapBtn: document.getElementById('closeMindmapBtn'),
                mindmapSelect: document.getElementById('mindmapSelect'),
                newMindmapBtn: document.getElementById('newMindmapBtn'),
                deleteMindmapBtn: document.getElementById('deleteMindmapBtn'),
                mmZoomOutBtn: document.getElementById('mmZoomOutBtn'),
                mmZoomInBtn: document.getElementById('mmZoomInBtn'),
                mmZoomLabel: document.getElementById('mmZoomLabel'),
                mmResetViewBtn: document.getElementById('mmResetViewBtn'),
                mmExportMdBtn: document.getElementById('mmExportMdBtn'),
                mmExportJsonBtn: document.getElementById('mmExportJsonBtn'),
                mmViewport: document.getElementById('mmViewport'),
                mmTransformLayer: document.getElementById('mmTransformLayer'),
                mmSvgLines: document.getElementById('mmSvgLines'),
                mmNodesLayer: document.getElementById('mmNodesLayer'),
                mmQuickAddChildBtn: document.getElementById('mmQuickAddChildBtn'),
                mmQuickAddSiblingBtn: document.getElementById('mmQuickAddSiblingBtn'),
                mmQuickDeleteNodeBtn: document.getElementById('mmQuickDeleteNodeBtn'),
                mmNodeTextInput: document.getElementById('mmNodeTextInput'),
                mmColorPalette: document.getElementById('mmColorPalette'),
                mmTitleInput: document.getElementById('mmTitleInput'),

                toast: document.getElementById('toast')
            };

            // ================= 初始化 =================
            async function init() {
                initTheme();
                initWallpaper();
                await openMediaDB();
                loadDiaries();
                loadMindmaps();
                renderMoodFilters();
                renderPickers();
                renderWallpaperPresets();
                renderMmColorPalette();
                renderList();

                if (window.innerWidth >= 768 && state.diaries.length > 0) {
                    await selectDiary(state.diaries[0].id);
                } else {
                    updateEditorVisibility();
                }

                bindEvents();
            }

            // ================= 主题管理 =================
            function initTheme() {
                const savedTheme = localStorage.getItem(STORAGE_KEY_THEME);
                const prefersDark = window.matchMedia && window.matchMedia('(prefers-color-scheme: dark)').matches;
                applyTheme(savedTheme ? savedTheme === 'dark' : prefersDark);
            }

            function applyTheme(isDark) {
                document.documentElement.classList.toggle('dark', isDark);
                els.sunIcon.classList.toggle('hidden', !isDark);
                els.moonIcon.classList.toggle('hidden', isDark);
                localStorage.setItem(STORAGE_KEY_THEME, isDark ? 'dark' : 'light');
            }

            // ================= 壁纸管理 =================
            function initWallpaper() {
                try {
                    const saved = localStorage.getItem(STORAGE_KEY_WALLPAPER);
                    if (saved) state.wallpaper = { ...state.wallpaper, ...JSON.parse(saved) };
                } catch (e) {}
                els.glassOpacitySlider.value = state.wallpaper.opacity;
                els.glassBlurSlider.value = state.wallpaper.blur;
                applyWallpaper();
            }

            function saveWallpaper() {
                try {
                    localStorage.setItem(STORAGE_KEY_WALLPAPER, JSON.stringify(state.wallpaper));
                } catch (e) {
                    showToast('壁纸图片过大，请尝试更小的图片');
                }
            }

            function applyWallpaper() {
                const { type, value, opacity, blur } = state.wallpaper;
                els.glassOpacityVal.textContent = `${opacity}%`;
                els.glassBlurVal.textContent = `${blur}px`;
                document.documentElement.style.setProperty('--glass-opacity', (opacity / 100).toFixed(2));
                document.documentElement.style.setProperty('--glass-blur', `${blur}px`);

                if (type === 'preset' && value) {
                    document.body.classList.add('has-wallpaper');
                    els.wallpaperLayer.style.backgroundImage = value;
                } else if (type === 'image' && value) {
                    document.body.classList.add('has-wallpaper');
                    els.wallpaperLayer.style.backgroundImage = `url("${value}")`;
                } else {
                    document.body.classList.remove('has-wallpaper');
                    els.wallpaperLayer.style.backgroundImage = 'none';
                }
            }

            function renderWallpaperPresets() {
                els.wallpaperPresetsGrid.innerHTML = WALLPAPER_PRESETS.map(p => `
                    <button type="button" data-css="${p.css}" class="wp-preset-btn h-14 rounded-xl shadow-sm border border-black/10 hover:scale-105 transition-transform relative overflow-hidden" style="background:${p.css}" title="${p.name}">
                        <span class="absolute bottom-0 inset-x-0 text-[10px] py-0.5 bg-black/25 text-white text-center backdrop-blur-xs">${p.name}</span>
                    </button>
                `).join('');
            }

            function compressImageFile(file, maxWidth = 1024, quality = 0.75) {
                return new Promise((resolve, reject) => {
                    const reader = new FileReader();
                    reader.onload = (e) => {
                        const img = new Image();
                        img.onload = () => {
                            let { width, height } = img;
                            if (width > maxWidth) {
                                height = Math.round((height * maxWidth) / width);
                                width = maxWidth;
                            }
                            const canvas = document.createElement('canvas');
                            canvas.width = width;
                            canvas.height = height;
                            const ctx = canvas.getContext('2d');
                            ctx.drawImage(img, 0, 0, width, height);
                            resolve(canvas.toDataURL('image/jpeg', quality));
                        };
                        img.onerror = reject;
                        img.src = e.target.result;
                    };
                    reader.onerror = reject;
                    reader.readAsDataURL(file);
                });
            }

            // ================= 日记数据与渲染 =================
            function loadDiaries() {
                try {
                    const raw = localStorage.getItem(STORAGE_KEY_DIARIES);
                    state.diaries = raw ? JSON.parse(raw) : [...DEFAULT_DIARIES];
                    state.diaries.forEach(d => {
                        if (!Array.isArray(d.images)) d.images = [];
                        if (!Array.isArray(d.audios)) d.audios = [];
                        if (!Array.isArray(d.tags)) d.tags = [];
                    });
                    if (!raw) saveDiariesToStorage();
                    sortDiaries();
                } catch (e) {
                    state.diaries = [...DEFAULT_DIARIES];
                }
            }

            function saveDiariesToStorage() {
                try {
                    localStorage.setItem(STORAGE_KEY_DIARIES, JSON.stringify(state.diaries));
                } catch (e) {
                    showToast('本地存储空间已满，请及时导出备份');
                }
            }

            function sortDiaries() {
                state.diaries.sort((a, b) => (b.date !== a.date ? b.date.localeCompare(a.date) : (b.updatedAt || 0) - (a.updatedAt || 0)));
            }

            function renderMoodFilters() {
                const allBtn = `<button data-mood="all" class="mood-filter-btn flex-shrink-0 px-2.5 py-1 rounded-lg text-xs font-medium transition-all ${state.filterMood === 'all' ? 'bg-ink-800 text-paper-50 dark:bg-warm-400 dark:text-zinc-900' : 'bg-paper-100/80 dark:bg-zinc-800 text-zinc-600 dark:text-zinc-400 hover:bg-paper-200 dark:hover:bg-zinc-700'}">全部</button>`;
                const moodBtns = MOODS.map(m => `<button data-mood="${m.id}" title="筛选：${m.label}" class="mood-filter-btn flex-shrink-0 px-2 py-1 rounded-lg text-xs font-medium transition-all flex items-center gap-1 ${state.filterMood === m.id ? 'bg-ink-800 text-paper-50 dark:bg-warm-400 dark:text-zinc-900' : 'bg-paper-100/80 dark:bg-zinc-800 text-zinc-600 dark:text-zinc-400 hover:bg-paper-200 dark:hover:bg-zinc-700'}"><span>${m.icon}</span><span class="hidden sm:inline">${m.label}</span></button>`).join('');
                els.moodFilterContainer.innerHTML = allBtn + moodBtns;
            }

            function renderPickers() {
                els.moodPicker.innerHTML = MOODS.map(m => `<button type="button" data-mood="${m.id}" title="${m.label}" class="mood-pick-btn w-8 h-8 rounded-lg flex items-center justify-center text-base transition-all hover:scale-110 hover:bg-paper-100 dark:hover:bg-zinc-800 opacity-50 grayscale">${m.icon}</button>`).join('');
                els.weatherPicker.innerHTML = WEATHERS.map(w => `<button type="button" data-weather="${w.id}" title="${w.label}" class="weather-pick-btn w-8 h-8 rounded-lg flex items-center justify-center text-base transition-all hover:scale-110 hover:bg-paper-100 dark:hover:bg-zinc-800 opacity-50 grayscale">${w.icon}</button>`).join('');
            }

            function getFilteredDiaries() {
                const q = state.searchQuery.trim().toLowerCase();
                return state.diaries.filter(d => {
                    if (state.filterMood !== 'all' && d.mood !== state.filterMood) return false;
                    if (!q) return true;
                    return (d.title || '').toLowerCase().includes(q) || (d.content || '').toLowerCase().includes(q) || (d.tags || []).some(t => t.toLowerCase().includes(q));
                });
            }

            function renderList() {
                sortDiaries();
                const filtered = getFilteredDiaries();
                els.diaryCountText.textContent = `共 ${state.diaries.length} 篇日记`;

                if (filtered.length === 0) {
                    els.diaryList.innerHTML = `<div class="py-12 text-center text-zinc-400 dark:text-zinc-500 text-sm"><p class="mb-1">没有找到相关日记</p></div>`;
                    return;
                }

                els.diaryList.innerHTML = filtered.map(d => {
                    const isActive = d.id === state.activeId;
                    const moodObj = MOODS.find(m => m.id === d.mood) || MOODS[0];
                    const weatherObj = WEATHERS.find(w => w.id === d.weather) || WEATHERS[0];
                    const excerpt = (d.content || '').replace(/\n+/g, ' ').trim() || '暂无正文内容...';
                    const title = (d.title || '').trim() || '无标题日记';
                    const imgCount = (d.images || []).length;
                    const audioCount = (d.audios || []).length;

                    return `
                        <div data-id="${d.id}" class="diary-card cursor-pointer p-3.5 rounded-2xl border transition-all duration-200 ${
                            isActive 
                                ? 'bg-white/95 dark:bg-[#242429]/95 border-warm-400/60 shadow-sm ring-1 ring-warm-400/20' 
                                : 'bg-paper-100/50 dark:bg-zinc-800/30 border-transparent hover:bg-paper-100/90 dark:hover:bg-zinc-800/70'
                        }">
                            <div class="flex items-center justify-between text-[11px] text-zinc-400 dark:text-zinc-500 mb-1.5">
                                <span class="font-medium">${formatFriendlyDate(d.date)}</span>
                                <span class="flex items-center gap-1.5 text-sm">
                                    ${imgCount ? `<span class="text-[10px] px-1.5 py-0.5 rounded bg-paper-200/70 dark:bg-zinc-700 text-zinc-500 dark:text-zinc-300">🖼 ${imgCount}</span>` : ''}
                                    ${audioCount ? `<span class="text-[10px] px-1.5 py-0.5 rounded bg-paper-200/70 dark:bg-zinc-700 text-zinc-500 dark:text-zinc-300">🎙 ${audioCount}</span>` : ''}
                                    <span>${moodObj.icon}</span>
                                    <span>${weatherObj.icon}</span>
                                </span>
                            </div>
                            <h3 class="font-serif font-bold text-[15px] text-ink-800 dark:text-zinc-100 truncate mb-1">${escapeHtml(title)}</h3>
                            <p class="text-xs text-zinc-500 dark:text-zinc-400 line-clamp-2 leading-relaxed mb-2">${escapeHtml(excerpt)}</p>
                            ${(d.tags && d.tags.length > 0) ? `
                                <div class="flex flex-wrap gap-1">
                                    ${d.tags.slice(0, 3).map(t => `<span class="px-2 py-0.5 text-[10px] rounded-md bg-paper-200/70 dark:bg-zinc-700/70 text-ink-700 dark:text-zinc-300"># ${escapeHtml(t)}</span>`).join('')}
                                </div>
                            ` : ''}
                        </div>
                    `;
                }).join('');
            }

            function renderEditorTags(tags = []) {
                els.tagsContainer.innerHTML = tags.map((tag, idx) => `
                    <span class="inline-flex items-center gap-1 px-2.5 py-1 rounded-lg text-xs bg-paper-100/90 dark:bg-zinc-800 text-ink-700 dark:text-zinc-300">
                        <span># ${escapeHtml(tag)}</span>
                        <button type="button" data-idx="${idx}" class="remove-tag-btn text-zinc-400 hover:text-rose-500 transition-colors">×</button>
                    </span>
                `).join('');
            }

            function updatePickerActiveStates(moodId, weatherId) {
                document.querySelectorAll('.mood-pick-btn').forEach(btn => {
                    const active = btn.dataset.mood === moodId;
                    btn.classList.toggle('opacity-50', !active);
                    btn.classList.toggle('grayscale', !active);
                    btn.classList.toggle('bg-warm-400/15', active);
                    btn.classList.toggle('ring-1', active);
                    btn.classList.toggle('ring-warm-400/40', active);
                    btn.classList.toggle('scale-110', active);
                });
                document.querySelectorAll('.weather-pick-btn').forEach(btn => {
                    const active = btn.dataset.weather === weatherId;
                    btn.classList.toggle('opacity-50', !active);
                    btn.classList.toggle('grayscale', !active);
                    btn.classList.toggle('bg-sky-400/15', active);
                    btn.classList.toggle('ring-1', active);
                    btn.classList.toggle('ring-sky-400/40', active);
                    btn.classList.toggle('scale-110', active);
                });
            }

            function updateEditorVisibility() {
                const hasActive = !!state.activeId;
                els.emptyEditorState.classList.toggle('hidden', hasActive);
                els.editorFormContainer.classList.toggle('hidden', !hasActive);
                els.deleteDiaryBtn.classList.toggle('hidden', !hasActive);
                els.addImageBtn.classList.toggle('hidden', !hasActive);
                els.addAudioBtn.classList.toggle('hidden', !hasActive);
                els.wordCountDisplay.classList.toggle('hidden', !hasActive);
                els.saveStatus.classList.toggle('hidden', !hasActive);
            }

            function updateWordCount() {
                const text = (els.diaryContentInput.value || '').replace(/\s+/g, '');
                els.wordCountDisplay.textContent = `${text.length} 字`;
            }

            // ================= 渲染日记内的图片与音频 =================
            function revokeObjectUrls() {
                state.objectUrls.forEach(u => URL.revokeObjectURL(u));
                state.objectUrls = [];
            }

            async function renderDiaryAttachments(diary) {
                revokeObjectUrls();

                // 图片画廊
                const imgIds = diary.images || [];
                els.diaryImagesSection.classList.toggle('hidden', imgIds.length === 0);
                els.diaryImagesGrid.innerHTML = '';
                for (const id of imgIds) {
                    const item = await getMediaItem(id);
                    if (!item || !item.dataUrl) continue;
                    const card = document.createElement('div');
                    card.className = 'relative group rounded-xl overflow-hidden aspect-square bg-paper-100 dark:bg-zinc-800 border border-paper-200/70 dark:border-zinc-700/60 shadow-xs';
                    card.innerHTML = `
                        <img src="${item.dataUrl}" alt="日记图片" class="w-full h-full object-cover cursor-zoom-in transition-transform duration-300 group-hover:scale-105">
                        <button type="button" data-img-id="${id}" title="删除图片" class="delete-img-btn absolute top-1.5 right-1.5 w-6 h-6 rounded-full bg-black/60 text-white text-xs opacity-0 group-hover:opacity-100 transition-opacity flex items-center justify-center hover:bg-rose-500">×</button>
                    `;
                    card.querySelector('img').addEventListener('click', () => {
                        els.lightboxImage.src = item.dataUrl;
                        els.lightboxModal.classList.remove('hidden');
                    });
                    els.diaryImagesGrid.appendChild(card);
                }

                // 音频列表
                const audioIds = diary.audios || [];
                els.diaryAudiosSection.classList.toggle('hidden', audioIds.length === 0);
                els.diaryAudiosList.innerHTML = '';
                for (const id of audioIds) {
                    const item = await getMediaItem(id);
                    if (!item || !item.blob) continue;
                    const url = URL.createObjectURL(item.blob);
                    state.objectUrls.push(url);
                    const row = document.createElement('div');
                    row.className = 'p-3 rounded-xl bg-paper-50/90 dark:bg-zinc-800/70 border border-paper-200/80 dark:border-zinc-700/60 flex flex-col gap-2';
                    row.innerHTML = `
                        <div class="flex items-center justify-between text-xs">
                            <span class="font-medium text-ink-800 dark:text-zinc-200 truncate flex items-center gap-1.5">
                                <span>🎙️</span> ${escapeHtml(item.name || '语音记录')}
                            </span>
                            <button type="button" data-audio-id="${id}" class="delete-audio-btn text-zinc-400 hover:text-rose-500 transition-colors text-xs px-1">删除</button>
                        </div>
                        <audio controls src="${url}" class="w-full h-8"></audio>
                    `;
                    els.diaryAudiosList.appendChild(row);
                }
            }

            // ================= 日记操作 =================
            function getActiveDiary() {
                return state.diaries.find(d => d.id === state.activeId) || null;
            }

            async function selectDiary(id) {
                state.activeId = id;
                const diary = getActiveDiary();
                if (!diary) {
                    updateEditorVisibility();
                    return;
                }
                els.diaryDateInput.value = diary.date || getTodayString();
                els.diaryTitleInput.value = diary.title || '';
                els.diaryContentInput.value = diary.content || '';
                renderEditorTags(diary.tags || []);
                updatePickerActiveStates(diary.mood || 'calm', diary.weather || 'sunny');
                updateWordCount();
                updateEditorVisibility();
                setSaveStatus('saved');
                renderList();
                await renderDiaryAttachments(diary);

                if (window.innerWidth < 768) {
                    els.sidebar.classList.add('hidden');
                    els.editorPanel.classList.remove('hidden');
                    els.editorPanel.classList.add('flex');
                }
            }

            function createNewDiary() {
                const newDiary = {
                    id: 'diary-' + Date.now() + '-' + Math.random().toString(36).slice(2, 6),
                    date: getTodayString(),
                    title: '',
                    content: '',
                    mood: 'calm',
                    weather: 'sunny',
                    tags: [],
                    images: [],
                    audios: [],
                    updatedAt: Date.now()
                };
                state.diaries.unshift(newDiary);
                saveDiariesToStorage();
                state.filterMood = 'all';
                state.searchQuery = '';
                els.searchInput.value = '';
                els.clearSearchBtn.classList.add('hidden');
                renderMoodFilters();
                selectDiary(newDiary.id);
                setTimeout(() => els.diaryTitleInput.focus(), 100);
            }

            function scheduleAutoSave() {
                setSaveStatus('saving');
                clearTimeout(state.saveTimer);
                state.saveTimer = setTimeout(() => {
                    const diary = getActiveDiary();
                    if (!diary) return;
                    diary.date = els.diaryDateInput.value || getTodayString();
                    diary.title = els.diaryTitleInput.value;
                    diary.content = els.diaryContentInput.value;
                    diary.updatedAt = Date.now();
                    saveDiariesToStorage();
                    renderList();
                    setSaveStatus('saved');
                }, 400);
            }

            function setSaveStatus(status) {
                els.saveStatus.innerHTML = status === 'saving'
                    ? `<span class="w-1.5 h-1.5 rounded-full bg-amber-400 animate-pulse"></span><span>保存中...</span>`
                    : `<span class="w-1.5 h-1.5 rounded-full bg-emerald-400"></span><span>已保存</span>`;
            }

            async function deleteActiveDiary() {
                const diary = getActiveDiary();
                if (!diary) return;
                // 同步清理 IndexedDB 中的媒体附件
                for (const id of (diary.images || [])) await deleteMediaItem(id);
                for (const id of (diary.audios || [])) await deleteMediaItem(id);

                state.diaries = state.diaries.filter(d => d.id !== diary.id);
                saveDiariesToStorage();
                state.activeId = null;

                if (window.innerWidth < 768) {
                    els.editorPanel.classList.add('hidden');
                    els.editorPanel.classList.remove('flex');
                    els.sidebar.classList.remove('hidden');
                } else if (state.diaries.length > 0) {
                    await selectDiary(state.diaries[0].id);
                }

                renderList();
                updateEditorVisibility();
                showToast('已删除日记');
            }

            // ================= 录音控制 (MediaRecorder) =================
            async function startRecording() {
                els.audioDropdown.classList.add('hidden');
                if (!navigator.mediaDevices || !navigator.mediaDevices.getUserMedia) {
                    showToast('当前浏览器不支持麦克风录音');
                    return;
                }
                try {
                    const stream = await navigator.mediaDevices.getUserMedia({ audio: true });
                    state.recordStream = stream;
                    state.recordChunks = [];
                    state.isCancelingRecord = false;
                    const recorder = new MediaRecorder(stream);
                    state.mediaRecorder = recorder;

                    recorder.ondataavailable = (e) => {
                        if (e.data && e.data.size > 0) state.recordChunks.push(e.data);
                    };
                    recorder.onstop = async () => {
                        stream.getTracks().forEach(t => t.stop());
                        clearInterval(state.recordTimerInterval);
                        els.recordingBar.classList.add('hidden');

                        if (state.isCancelingRecord || state.recordChunks.length === 0) return;
                        const diary = getActiveDiary();
                        if (!diary) return;
                        const blob = new Blob(state.recordChunks, { type: recorder.mimeType || 'audio/webm' });
                        const id = 'audio-' + Date.now();
                        await saveMediaItem({
                            id,
                            type: 'audio',
                            name: `语音记录 ${new Date().toLocaleTimeString('zh-CN', { hour12: false })}`,
                            blob
                        });
                        diary.audios = diary.audios || [];
                        diary.audios.push(id);
                        diary.updatedAt = Date.now();
                        saveDiariesToStorage();
                        await renderDiaryAttachments(diary);
                        renderList();
                        showToast('语音记录已保存');
                    };

                    recorder.start();
                    state.recordStartTime = Date.now();
                    els.recordTimerDisplay.textContent = '00:00';
                    els.recordingBar.classList.remove('hidden');
                    state.recordTimerInterval = setInterval(() => {
                        const sec = Math.floor((Date.now() - state.recordStartTime) / 1000);
                        const m = String(Math.floor(sec / 60)).padStart(2, '0');
                        const s = String(sec % 60).padStart(2, '0');
                        els.recordTimerDisplay.textContent = `${m}:${s}`;
                    }, 500);
                } catch (err) {
                    showToast('无法访问麦克风，请检查浏览器权限');
                }
            }

            // ================= 导出功能 (TXT / MD / JSON) =================
            function formatDiaryAsTxt(d) {
                const moodObj = MOODS.find(m => m.id === d.mood) || MOODS[0];
                const weatherObj = WEATHERS.find(w => w.id === d.weather) || WEATHERS[0];
                const weekNames = ['星期日', '星期一', '星期二', '星期三', '星期四', '星期五', '星期六'];
                const weekDay = d.date ? weekNames[new Date(d.date + 'T00:00:00').getDay()] : '';
                const tagsStr = (d.tags && d.tags.length > 0) ? d.tags.map(t => '#' + t).join(' ') : '无';
                const imgCount = (d.images || []).length;
                const audioCount = (d.audios || []).length;

                return [
                    '========================================',
                    `标题：${d.title || '无标题日记'}`,
                    `日期：${d.date} ${weekDay}`,
                    `心情：${moodObj.label} ${moodObj.icon}  |  天气：${weatherObj.label} ${weatherObj.icon}`,
                    `标签：${tagsStr}`,
                    `附件：图片 ${imgCount} 张，音频 ${audioCount} 段`,
                    '----------------------------------------',
                    '',
                    d.content || '（暂无正文内容）',
                    '',
                    '========================================'
                ].join('\n');
            }

            function exportCurrentAsTxt() {
                const diary = getActiveDiary();
                if (!diary) {
                    showToast('请先选择一篇日记');
                    return;
                }
                const title = (diary.title || '无标题日记').replace(/[\\/:*?"<>|]/g, '_');
                downloadFile(formatDiaryAsTxt(diary), `${diary.date}_${title}.txt`, 'text/plain');
                showToast('已导出当前日记为 TXT');
            }

            function exportAllAsTxt() {
                if (state.diaries.length === 0) {
                    showToast('暂无可导出的日记');
                    return;
                }
                const header = `拾光日记 · 全部导出（共 ${state.diaries.length} 篇）\n导出时间：${new Date().toLocaleString('zh-CN')}\n\n`;
                const content = header + state.diaries.map(formatDiaryAsTxt).join('\n\n');
                downloadFile(content, `拾光日记全部合集_${getTodayString()}.txt`, 'text/plain');
                showToast('已导出全部日记为 TXT');
            }

            function exportAsJson() {
                downloadFile(JSON.stringify(state.diaries, null, 2), `拾光日记备份_${getTodayString()}.json`, 'application/json');
                showToast('已导出 JSON 备份文件');
            }

            function exportAsMarkdown() {
                const mdContent = state.diaries.map(d => {
                    const moodObj = MOODS.find(m => m.id === d.mood) || MOODS[0];
                    const weatherObj = WEATHERS.find(w => w.id === d.weather) || WEATHERS[0];
                    const tagsLine = (d.tags && d.tags.length > 0) ? `\n> 标签：${d.tags.map(t => '#' + t).join(' ')}` : '';
                    return `## ${d.title || '无标题日记'}\n> 日期：${d.date} | 心情：${moodObj.icon} ${moodObj.label} | 天气：${weatherObj.icon} ${weatherObj.label}${tagsLine}\n\n${d.content || ''}\n\n---\n`;
                }).join('\n');
                downloadFile('# 拾光日记导出\n\n' + mdContent, `拾光日记_${getTodayString()}.md`, 'text/markdown');
                showToast('已导出 Markdown 文档');
            }

            function importFromJson(file) {
                const reader = new FileReader();
                reader.onload = function(e) {
                    try {
                        const imported = JSON.parse(e.target.result);
                        if (!Array.isArray(imported)) throw new Error();
                        const existingIds = new Set(state.diaries.map(d => d.id));
                        let added = 0;
                        imported.forEach(item => {
                            if (item && item.date && !existingIds.has(item.id)) {
                                state.diaries.push({
                                    ...item,
                                    id: item.id || ('diary-' + Date.now() + '-' + Math.random().toString(36).slice(2, 6)),
                                    images: Array.isArray(item.images) ? item.images : [],
                                    audios: Array.isArray(item.audios) ? item.audios : [],
                                    tags: Array.isArray(item.tags) ? item.tags : []
                                });
                                added++;
                            }
                        });
                        sortDiaries();
                        saveDiariesToStorage();
                        renderList();
                        els.dataModal.classList.add('hidden');
                        showToast(`成功导入 ${added} 篇日记`);
                    } catch {
                        showToast('导入失败：无效的 JSON 文件');
                    }
                };
                reader.readAsText(file);
            }

            // ================= 思维导图模块 =================
            function loadMindmaps() {
                try {
                    const raw = localStorage.getItem(STORAGE_KEY_MINDMAPS);
                    state.mindmaps = raw ? JSON.parse(raw) : JSON.parse(JSON.stringify(DEFAULT_MINDMAPS));
                    if (!raw) saveMindmaps();
                } catch {
                    state.mindmaps = JSON.parse(JSON.stringify(DEFAULT_MINDMAPS));
                }
                if (state.mindmaps.length > 0) {
                    state.activeMindmapId = state.mindmaps[0].id;
                    state.selectedNodeId = state.mindmaps[0].root.id;
                }
            }

            function saveMindmaps() {
                try {
                    localStorage.setItem(STORAGE_KEY_MINDMAPS, JSON.stringify(state.mindmaps));
                } catch {
                    showToast('思维导图保存失败，存储空间不足');
                }
            }

            function getActiveMindmap() {
                return state.mindmaps.find(m => m.id === state.activeMindmapId) || null;
            }

            function findNodeAndParent(root, targetId, parent = null) {
                if (root.id === targetId) return { node: root, parent };
                for (const child of (root.children || [])) {
                    const res = findNodeAndParent(child, targetId, root);
                    if (res) return res;
                }
                return null;
            }

            function renderMmColorPalette() {
                els.mmColorPalette.innerHTML = MM_COLORS.map(c => `
                    <button type="button" data-color="${c}" class="mm-color-btn w-6 h-6 rounded-full border-2 border-white dark:border-zinc-700 shadow-xs hover:scale-110 transition-transform" style="background:${c}"></button>
                `).join('');
            }

            function renderMindmapSelect() {
                els.mindmapSelect.innerHTML = state.mindmaps.map(m => `<option value="${m.id}" ${m.id === state.activeMindmapId ? 'selected' : ''}>${escapeHtml(m.title)}</option>`).join('');
            }

            function updateMmTransform() {
                const { x, y, scale } = state.mmTransform;
                els.mmTransformLayer.style.transform = `translate(${x}px, ${y}px) scale(${scale})`;
                els.mmZoomLabel.textContent = `${Math.round(scale * 100)}%`;
            }

            function renderMindmap() {
                renderMindmapSelect();
                const mm = getActiveMindmap();
                if (!mm) return;
                els.mmTitleInput.value = mm.title;

                // 计算自动树状布局（向右展开）
                const X_GAP = 210;
                const Y_GAP = 64;
                let leafIndex = 0;
                const positionedNodes = [];
                const edges = [];

                function layout(node, depth = 0) {
                    const children = node.children || [];
                    let y = 0;
                    if (children.length === 0) {
                        y = leafIndex * Y_GAP;
                        leafIndex++;
                    } else {
                        const childCoords = children.map(c => layout(c, depth + 1));
                        y = (childCoords[0].y + childCoords[childCoords.length - 1].y) / 2;
                        childCoords.forEach(cc => edges.push({ from: { x: depth * X_GAP, y }, to: cc }));
                    }
                    const pos = { node, x: depth * X_GAP, y, depth };
                    positionedNodes.push(pos);
                    return pos;
                }

                layout(mm.root, 0);

                // 绘制 SVG 贝塞尔曲线
                els.mmSvgLines.innerHTML = edges.map(e => {
                    const x1 = e.from.x + 150;
                    const y1 = e.from.y + 20;
                    const x2 = e.to.x;
                    const y2 = e.to.y + 20;
                    const cx = (x1 + x2) / 2;
                    return `<path d="M ${x1} ${y1} C ${cx} ${y1}, ${cx} ${y2}, ${x2} ${y2}" fill="none" stroke="${e.to.node.color || '#D98E54'}" stroke-width="2" stroke-opacity="0.7" />`;
                }).join('');

                // 渲染节点卡片
                els.mmNodesLayer.innerHTML = positionedNodes.map(p => {
                    const isSelected = p.node.id === state.selectedNodeId;
                    const bg = p.depth === 0 ? (p.node.color || '#D98E54') : '';
                    const colorStyle = p.depth === 0
                        ? `background:${bg}; color:#fff; border-color:transparent;`
                        : `border-left:4px solid ${p.node.color || '#D98E54'};`;
                    return `
                        <div data-node-id="${p.node.id}" class="mm-node absolute w-[150px] min-h-[40px] px-3 py-2 rounded-xl text-xs font-medium shadow-sm cursor-pointer transition-shadow flex items-center break-all leading-snug ${
                            p.depth === 0 ? 'font-bold text-sm shadow-md' : 'bg-white dark:bg-[#242429] text-ink-800 dark:text-zinc-100 border border-paper-200 dark:border-zinc-700'
                        } ${isSelected ? 'ring-2 ring-warm-400 shadow-md' : 'hover:shadow-md'}" style="left:${p.x}px; top:${p.y}px; ${colorStyle}">
                            ${escapeHtml(p.node.text)}
                        </div>
                    `;
                }).join('');

                // 同步右侧属性栏
                const found = findNodeAndParent(mm.root, state.selectedNodeId);
                els.mmNodeTextInput.value = found ? found.node.text : '';
                updateMmTransform();
            }

            function exportMindmapMarkdown() {
                const mm = getActiveMindmap();
                if (!mm) return;
                function toMd(node, level = 0) {
                    const prefix = '  '.repeat(level) + (level === 0 ? '# ' : '- ');
                    let str = prefix + node.text + '\n';
                    (node.children || []).forEach(c => { str += toMd(c, level + 1); });
                    return str;
                }
                downloadFile(toMd(mm.root), `${mm.title || '思维导图'}.md`, 'text/markdown');
                showToast('已导出思维导图大纲 Markdown');
            }

            // ================= 事件绑定 =================
            function bindEvents() {
                els.themeToggleBtn.addEventListener('click', () => applyTheme(!document.documentElement.classList.contains('dark')));
                els.newDiaryBtn.addEventListener('click', createNewDiary);
                els.emptyNewBtn.addEventListener('click', createNewDiary);

                els.mobileBackBtn.addEventListener('click', () => {
                    els.editorPanel.classList.add('hidden');
                    els.editorPanel.classList.remove('flex');
                    els.sidebar.classList.remove('hidden');
                });

                els.diaryList.addEventListener('click', (e) => {
                    const card = e.target.closest('.diary-card');
                    if (card) selectDiary(card.dataset.id);
                });

                els.searchInput.addEventListener('input', (e) => {
                    state.searchQuery = e.target.value;
                    els.clearSearchBtn.classList.toggle('hidden', !state.searchQuery);
                    renderList();
                });

                els.clearSearchBtn.addEventListener('click', () => {
                    state.searchQuery = '';
                    els.searchInput.value = '';
                    els.clearSearchBtn.classList.add('hidden');
                    renderList();
                });

                els.moodFilterContainer.addEventListener('click', (e) => {
                    const btn = e.target.closest('.mood-filter-btn');
                    if (!btn) return;
                    state.filterMood = btn.dataset.mood;
                    renderMoodFilters();
                    renderList();
                });

                els.diaryDateInput.addEventListener('change', scheduleAutoSave);
                els.diaryTitleInput.addEventListener('input', scheduleAutoSave);
                els.diaryContentInput.addEventListener('input', () => { updateWordCount(); scheduleAutoSave(); });

                els.moodPicker.addEventListener('click', (e) => {
                    const btn = e.target.closest('.mood-pick-btn');
                    const d = getActiveDiary();
                    if (!btn || !d) return;
                    d.mood = btn.dataset.mood;
                    updatePickerActiveStates(d.mood, d.weather);
                    scheduleAutoSave();
                });

                els.weatherPicker.addEventListener('click', (e) => {
                    const btn = e.target.closest('.weather-pick-btn');
                    const d = getActiveDiary();
                    if (!btn || !d) return;
                    d.weather = btn.dataset.weather;
                    updatePickerActiveStates(d.mood, d.weather);
                    scheduleAutoSave();
                });

                els.tagInput.addEventListener('keydown', (e) => {
                    if (e.key === 'Enter') {
                        e.preventDefault();
                        const val = els.tagInput.value.trim();
                        const d = getActiveDiary();
                        if (val && d && !d.tags.includes(val)) {
                            d.tags.push(val);
                            renderEditorTags(d.tags);
                            scheduleAutoSave();
                        }
                        els.tagInput.value = '';
                    }
                });

                els.tagsContainer.addEventListener('click', (e) => {
                    const btn = e.target.closest('.remove-tag-btn');
                    const d = getActiveDiary();
                    if (!btn || !d) return;
                    d.tags.splice(parseInt(btn.dataset.idx, 10), 1);
                    renderEditorTags(d.tags);
                    scheduleAutoSave();
                });

                // 图片上传与删除
                els.addImageBtn.addEventListener('click', () => els.imageUploadInput.click());
                els.imageUploadInput.addEventListener('change', async (e) => {
                    const diary = getActiveDiary();
                    if (!diary) return;
                    const files = Array.from(e.target.files || []);
                    for (const file of files) {
                        try {
                            const dataUrl = await compressImageFile(file, 1024, 0.75);
                            const id = 'img-' + Date.now() + '-' + Math.random().toString(36).slice(2, 5);
                            await saveMediaItem({ id, type: 'image', name: file.name, dataUrl });
                            diary.images = diary.images || [];
                            diary.images.push(id);
                        } catch {
                            showToast('图片处理失败，请重试');
                        }
                    }
                    e.target.value = '';
                    diary.updatedAt = Date.now();
                    saveDiariesToStorage();
                    await renderDiaryAttachments(diary);
                    renderList();
                    if (files.length) showToast(`已添加 ${files.length} 张图片`);
                });

                els.diaryImagesGrid.addEventListener('click', async (e) => {
                    const btn = e.target.closest('.delete-img-btn');
                    const diary = getActiveDiary();
                    if (!btn || !diary) return;
                    const imgId = btn.dataset.imgId;
                    diary.images = (diary.images || []).filter(id => id !== imgId);
                    await deleteMediaItem(imgId);
                    saveDiariesToStorage();
                    await renderDiaryAttachments(diary);
                    renderList();
                    showToast('已删除图片');
                });

                // 声音菜单与录音/上传
                els.addAudioBtn.addEventListener('click', (e) => {
                    e.stopPropagation();
                    els.audioDropdown.classList.toggle('hidden');
                });
                document.addEventListener('click', () => els.audioDropdown.classList.add('hidden'));
                els.startRecordBtn.addEventListener('click', startRecording);
                els.uploadAudioTriggerBtn.addEventListener('click', () => {
                    els.audioDropdown.classList.add('hidden');
                    els.audioUploadInput.click();
                });
                els.cancelRecordBtn.addEventListener('click', () => {
                    state.isCancelingRecord = true;
                    if (state.mediaRecorder && state.mediaRecorder.state !== 'inactive') state.mediaRecorder.stop();
                });
                els.stopRecordBtn.addEventListener('click', () => {
                    if (state.mediaRecorder && state.mediaRecorder.state !== 'inactive') state.mediaRecorder.stop();
                });
                els.audioUploadInput.addEventListener('change', async (e) => {
                    const diary = getActiveDiary();
                    const file = e.target.files[0];
                    if (!diary || !file) return;
                    const id = 'audio-' + Date.now();
                    await saveMediaItem({ id, type: 'audio', name: file.name, blob: file });
                    diary.audios = diary.audios || [];
                    diary.audios.push(id);
                    diary.updatedAt = Date.now();
                    e.target.value = '';
                    saveDiariesToStorage();
                    await renderDiaryAttachments(diary);
                    renderList();
                    showToast('已添加音频附件');
                });

                els.diaryAudiosList.addEventListener('click', async (e) => {
                    const btn = e.target.closest('.delete-audio-btn');
                    const diary = getActiveDiary();
                    if (!btn || !diary) return;
                    const audioId = btn.dataset.audioId;
                    diary.audios = (diary.audios || []).filter(id => id !== audioId);
                    await deleteMediaItem(audioId);
                    saveDiariesToStorage();
                    await renderDiaryAttachments(diary);
                    renderList();
                    showToast('已删除音频');
                });

                // 灯箱
                els.closeLightboxBtn.addEventListener('click', () => els.lightboxModal.classList.add('hidden'));
                els.lightboxModal.addEventListener('click', (e) => { if (e.target === els.lightboxModal) els.lightboxModal.classList.add('hidden'); });

                // 壁纸弹窗
                els.wallpaperBtn.addEventListener('click', () => els.wallpaperModal.classList.remove('hidden'));
                els.closeWallpaperModalBtn.addEventListener('click', () => els.wallpaperModal.classList.add('hidden'));
                els.uploadWallpaperBtn.addEventListener('click', () => els.wallpaperUploadInput.click());
                els.wallpaperUploadInput.addEventListener('change', async (e) => {
                    const file = e.target.files[0];
                    if (!file) return;
                    try {
                        const dataUrl = await compressImageFile(file, 1600, 0.78);
                        state.wallpaper.type = 'image';
                        state.wallpaper.value = dataUrl;
                        applyWallpaper();
                        saveWallpaper();
                        showToast('已应用自定义壁纸');
                    } catch {
                        showToast('壁纸图片加载失败');
                    }
                    e.target.value = '';
                });
                els.wallpaperPresetsGrid.addEventListener('click', (e) => {
                    const btn = e.target.closest('.wp-preset-btn');
                    if (!btn) return;
                    state.wallpaper.type = 'preset';
                    state.wallpaper.value = btn.dataset.css;
                    applyWallpaper();
                    saveWallpaper();
                    showToast('已切换预设壁纸');
                });
                els.resetWallpaperBtn.addEventListener('click', () => {
                    state.wallpaper.type = 'none';
                    state.wallpaper.value = '';
                    applyWallpaper();
                    saveWallpaper();
                    showToast('已恢复默认背景');
                });
                els.glassOpacitySlider.addEventListener('input', (e) => {
                    state.wallpaper.opacity = parseInt(e.target.value, 10);
                    applyWallpaper();
                    saveWallpaper();
                });
                els.glassBlurSlider.addEventListener('input', (e) => {
                    state.wallpaper.blur = parseInt(e.target.value, 10);
                    applyWallpaper();
                    saveWallpaper();
                });

                // 数据导出/备份弹窗
                els.dataMenuBtn.addEventListener('click', () => els.dataModal.classList.remove('hidden'));
                els.closeDataModalBtn.addEventListener('click', () => els.dataModal.classList.add('hidden'));
                els.exportCurrentTxtBtn.addEventListener('click', exportCurrentAsTxt);
                els.exportAllTxtBtn.addEventListener('click', exportAllAsTxt);
                els.exportJsonBtn.addEventListener('click', exportAsJson);
                els.exportMdBtn.addEventListener('click', exportAsMarkdown);
                els.triggerImportBtn.addEventListener('click', () => els.importJsonInput.click());
                els.importJsonInput.addEventListener('change', (e) => {
                    if (e.target.files[0]) { importFromJson(e.target.files[0]); e.target.value = ''; }
                });

                // 删除日记弹窗
                els.deleteDiaryBtn.addEventListener('click', () => els.deleteConfirmModal.classList.remove('hidden'));
                els.cancelDeleteBtn.addEventListener('click', () => els.deleteConfirmModal.classList.add('hidden'));
                els.confirmDeleteBtn.addEventListener('click', () => { els.deleteConfirmModal.classList.add('hidden'); deleteActiveDiary(); });

                [els.dataModal, els.wallpaperModal, els.deleteConfirmModal].forEach(m => {
                    m.addEventListener('click', (e) => { if (e.target === m) m.classList.add('hidden'); });
                });

                // 思维导图事件
                const openMm = () => { els.mindmapPanel.classList.remove('hidden'); renderMindmap(); };
                els.toggleMindmapBtn.addEventListener('click', openMm);
                els.openMindmapSidebarBtn.addEventListener('click', openMm);
                els.closeMindmapBtn.addEventListener('click', () => els.mindmapPanel.classList.add('hidden'));

                els.mindmapSelect.addEventListener('change', (e) => {
                    state.activeMindmapId = e.target.value;
                    const mm = getActiveMindmap();
                    state.selectedNodeId = mm ? mm.root.id : null;
                    renderMindmap();
                });

                els.newMindmapBtn.addEventListener('click', () => {
                    const mm = {
                        id: 'mm-' + Date.now(),
                        title: '新思维导图 ' + (state.mindmaps.length + 1),
                        updatedAt: Date.now(),
                        root: { id: 'node-' + Date.now(), text: '中心主题', color: '#D98E54', children: [] }
                    };
                    state.mindmaps.unshift(mm);
                    state.activeMindmapId = mm.id;
                    state.selectedNodeId = mm.root.id;
                    saveMindmaps();
                    renderMindmap();
                    showToast('已创建新思维导图');
                });

                els.deleteMindmapBtn.addEventListener('click', () => {
                    if (state.mindmaps.length <= 1) { showToast('至少保留一个思维导图'); return; }
                    state.mindmaps = state.mindmaps.filter(m => m.id !== state.activeMindmapId);
                    state.activeMindmapId = state.mindmaps[0].id;
                    state.selectedNodeId = state.mindmaps[0].root.id;
                    saveMindmaps();
                    renderMindmap();
                    showToast('已删除思维导图');
                });

                els.mmNodesLayer.addEventListener('click', (e) => {
                    const el = e.target.closest('.mm-node');
                    if (!el) return;
                    state.selectedNodeId = el.dataset.nodeId;
                    renderMindmap();
                });

                els.mmNodesLayer.addEventListener('dblclick', (e) => {
                    const el = e.target.closest('.mm-node');
                    if (!el) return;
                    state.selectedNodeId = el.dataset.nodeId;
                    els.mmNodeTextInput.focus();
                    els.mmNodeTextInput.select();
                });

                els.mmNodeTextInput.addEventListener('input', (e) => {
                    const mm = getActiveMindmap();
                    if (!mm) return;
                    const found = findNodeAndParent(mm.root, state.selectedNodeId);
                    if (found) { found.node.text = e.target.value; saveMindmaps(); renderMindmap(); }
                });

                els.mmTitleInput.addEventListener('input', (e) => {
                    const mm = getActiveMindmap();
                    if (!mm) return;
                    mm.title = e.target.value;
                    saveMindmaps();
                    renderMindmapSelect();
                });

                els.mmColorPalette.addEventListener('click', (e) => {
                    const btn = e.target.closest('.mm-color-btn');
                    const mm = getActiveMindmap();
                    if (!btn || !mm) return;
                    const found = findNodeAndParent(mm.root, state.selectedNodeId);
                    if (found) { found.node.color = btn.dataset.color; saveMindmaps(); renderMindmap(); }
                });

                els.mmQuickAddChildBtn.addEventListener('click', () => {
                    const mm = getActiveMindmap();
                    if (!mm) return;
                    const found = findNodeAndParent(mm.root, state.selectedNodeId);
                    if (!found) return;
                    const child = { id: 'node-' + Date.now(), text: '新分支', color: found.node.color || '#D98E54', children: [] };
                    found.node.children = found.node.children || [];
                    found.node.children.push(child);
                    state.selectedNodeId = child.id;
                    saveMindmaps();
                    renderMindmap();
                });

                els.mmQuickAddSiblingBtn.addEventListener('click', () => {
                    const mm = getActiveMindmap();
                    if (!mm) return;
                    const found = findNodeAndParent(mm.root, state.selectedNodeId);
                    if (!found || !found.parent) { showToast('根节点不能添加同级节点'); return; }
                    const sib = { id: 'node-' + Date.now(), text: '新节点', color: found.node.color || '#D98E54', children: [] };
                    found.parent.children.push(sib);
                    state.selectedNodeId = sib.id;
                    saveMindmaps();
                    renderMindmap();
                });

                els.mmQuickDeleteNodeBtn.addEventListener('click', () => {
                    const mm = getActiveMindmap();
                    if (!mm) return;
                    const found = findNodeAndParent(mm.root, state.selectedNodeId);
                    if (!found || !found.parent) { showToast('不能删除根节点'); return; }
                    found.parent.children = found.parent.children.filter(c => c.id !== found.node.id);
                    state.selectedNodeId = found.parent.id;
                    saveMindmaps();
                    renderMindmap();
                });

                // 导图画布拖拽平移与滚轮缩放
                els.mmViewport.addEventListener('mousedown', (e) => {
                    if (e.target.closest('.mm-node')) return;
                    state.mmDragging = true;
                    state.mmDragStart = { x: e.clientX - state.mmTransform.x, y: e.clientY - state.mmTransform.y };
                });
                window.addEventListener('mousemove', (e) => {
                    if (!state.mmDragging) return;
                    state.mmTransform.x = e.clientX - state.mmDragStart.x;
                    state.mmTransform.y = e.clientY - state.mmDragStart.y;
                    updateMmTransform();
                });
                window.addEventListener('mouseup', () => { state.mmDragging = false; });

                els.mmViewport.addEventListener('wheel', (e) => {
                    e.preventDefault();
                    const delta = e.deltaY > 0 ? -0.1 : 0.1;
                    state.mmTransform.scale = Math.min(2.2, Math.max(0.4, +(state.mmTransform.scale + delta).toFixed(2)));
                    updateMmTransform();
                }, { passive: false });

                els.mmZoomInBtn.addEventListener('click', () => { state.mmTransform.scale = Math.min(2.2, +(state.mmTransform.scale + 0.15).toFixed(2)); updateMmTransform(); });
                els.mmZoomOutBtn.addEventListener('click', () => { state.mmTransform.scale = Math.max(0.4, +(state.mmTransform.scale - 0.15).toFixed(2)); updateMmTransform(); });
                els.mmResetViewBtn.addEventListener('click', () => { state.mmTransform = { x: 80, y: 240, scale: 1 }; updateMmTransform(); });
                els.mmExportMdBtn.addEventListener('click', exportMindmapMarkdown);
                els.mmExportJsonBtn.addEventListener('click', () => {
                    const mm = getActiveMindmap();
                    if (mm) { downloadFile(JSON.stringify(mm, null, 2), `${mm.title || '思维导图'}.json`, 'application/json'); showToast('已导出导图 JSON'); }
                });

                window.addEventListener('resize', () => {
                    if (window.innerWidth >= 768) {
                        els.sidebar.classList.remove('hidden');
                        els.editorPanel.classList.remove('hidden');
                        els.editorPanel.classList.add('flex');
                    } else if (!state.activeId) {
                        els.editorPanel.classList.add('hidden');
                    }
                });
            }

            // ================= 工具函数 =================
            function getTodayString() { return new Date().toISOString().split('T')[0]; }
            function getOffsetDateString(offsetDays) {
                const d = new Date();
                d.setDate(d.getDate() + offsetDays);
                return d.toISOString().split('T')[0];
            }
            function formatFriendlyDate(dateStr) {
                if (dateStr === getTodayString()) return '今天';
                if (dateStr === getOffsetDateString(-1)) return '昨天';
                const p = dateStr.split('-');
                return p.length === 3 ? `${p[0]}年${parseInt(p[1])}月${parseInt(p[2])}日` : dateStr;
            }
            function escapeHtml(str) {
                return String(str).replace(/&/g, '&amp;').replace(/</g, '&lt;').replace(/>/g, '&gt;').replace(/"/g, '&quot;');
            }
            function downloadFile(content, filename, mimeType) {
                const blob = new Blob([content], { type: mimeType + ';charset=utf-8' });
                const url = URL.createObjectURL(blob);
                const a = document.createElement('a');
                a.href = url;
                a.download = filename;
                document.body.appendChild(a);
                a.click();
                document.body.removeChild(a);
                URL.revokeObjectURL(url);
            }
            let toastTimer;
            function showToast(msg) {
                els.toast.textContent = msg;
                els.toast.classList.remove('opacity-0', 'translate-y-2', 'pointer-events-none');
                clearTimeout(toastTimer);
                toastTimer = setTimeout(() => {
                    els.toast.classList.add('opacity-0', 'translate-y-2', 'pointer-events-none');
                }, 2400);
            }

            init();
        })();
    </script>
</body>
</html>
```
