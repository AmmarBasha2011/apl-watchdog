# مكتبة watchdog للغة APL

مراقبة الملفات. كلمات عربية للغة APL تلف حزمة Python الحقيقية `watchdog`.

## التثبيت

```
عمار مكتبة تحميل watchdog
```

أو من داخل مشروعك:

```apl
استورد watchdog
```

## الاستخدام

المكتبة بتلف حزمة Python اسمها `watchdog`، فلازم تكون متسطبة:

```
pip install watchdog
```

## الكلمات اللي بتضيفها

**227 عنصراً عربياً** (الدوال: 157، الثوابت: 70).

| الكلمة | تقابل في Python | النوع |
|---|---|---|
| `واتش_دوج_تريكس_اوتو_ريستارت_تريك` | `watchdog.tricks.AutoRestartTrick` | دالة |
| `واتش_دوج_تريكس_اوتو_ريستارت_تريك_إيقاف` | `watchdog.tricks.AutoRestartTrick.stop` | دالة |
| `واتش_دوج_تريكس_اوتو_ريستارت_تريك_بدء` | `watchdog.tricks.AutoRestartTrick.start` | دالة |
| `واتش_دوج_تريكس_اوتو_ريستارت_تريك_عند_أي_يفينت` | `watchdog.tricks.AutoRestartTrick.on_any_event` | دالة |
| `واتش_دوج_تريكس_تريك` | `watchdog.tricks.Trick` | دالة |
| `واتش_دوج_تريكس_تريك_جينيرات_يامل` | `watchdog.tricks.Trick.generate_yaml` | دالة |
| `واتش_دوج_تريكس_شيل_كوماند_تريك` | `watchdog.tricks.ShellCommandTrick` | دالة |
| `واتش_دوج_تريكس_شيل_كوماند_تريك_عند_أي_يفينت` | `watchdog.tricks.ShellCommandTrick.on_any_event` | دالة |
| `واتش_دوج_تريكس_شيل_كوماند_تريك_هل_بروسيس_رونينج` | `watchdog.tricks.ShellCommandTrick.is_process_running` | دالة |
| `واتش_دوج_تريكس_كيل_بروسيس` | `watchdog.tricks.kill_process` | دالة |
| `واتش_دوج_تريكس_لوجير_تريك` | `watchdog.tricks.LoggerTrick` | دالة |
| `واتش_دوج_تريكس_لوجير_تريك_عند_أي_يفينت` | `watchdog.tricks.LoggerTrick.on_any_event` | دالة |
| `واتش_دوج_واتشميدو_أضف_إلى_سيس_مسار` | `watchdog.watchmedo.add_to_sys_path` | دالة |
| `واتش_دوج_واتشميدو_ارجومينت` | `watchdog.watchmedo.argument` | دالة |
| `واتش_دوج_واتشميدو_اوتو_ريستارت` | `watchdog.watchmedo.auto_restart` | دالة |
| `واتش_دوج_واتشميدو_بارس_باتيرنس` | `watchdog.watchmedo.parse_patterns` | دالة |
| `واتش_دوج_واتشميدو_تريكس_جينيرات_يامل` | `watchdog.watchmedo.tricks_generate_yaml` | دالة |
| `واتش_دوج_واتشميدو_تريكس_فروم` | `watchdog.watchmedo.tricks_from` | دالة |
| `واتش_دوج_واتشميدو_حمّل_إعداد` | `watchdog.watchmedo.load_config` | دالة |
| `واتش_دوج_واتشميدو_ستشيدول_تريكس` | `watchdog.watchmedo.schedule_tricks` | دالة |
| `واتش_دوج_واتشميدو_سجل` | `watchdog.watchmedo.log` | دالة |
| `واتش_دوج_واتشميدو_سجل_ليفيل_خطأ` | `watchdog.watchmedo.LogLevelError` | دالة |
| `واتش_دوج_واتشميدو_شيل_كوماند` | `watchdog.watchmedo.shell_command` | دالة |
| `واتش_دوج_واتشميدو_كوماند` | `watchdog.watchmedo.command` | دالة |
| `واتش_دوج_واتشميدو_مسار_قسّم` | `watchdog.watchmedo.path_split` | دالة |
| `واتش_دوج_واتشميدو_مين` | `watchdog.watchmedo.main` | دالة |
| `واتش_دوج_واتشميدو_هيلب_فورماتير` | `watchdog.watchmedo.HelpFormatter` | دالة |
| `واتش_دوج_واتشميدو_وبسيرف_ويث` | `watchdog.watchmedo.observe_with` | دالة |
| `واتش_دوج_وبسيرفيرس_ابي_أساس_وبسيرفير` | `watchdog.observers.api.BaseObserver` | دالة |
| `واتش_دوج_وبسيرفيرس_ابي_أساس_وبسيرفير_أضف_هاندلير_فور_واتش` | `watchdog.observers.api.BaseObserver.add_handler_for_watch` | دالة |
| `واتش_دوج_وبسيرفيرس_ابي_أساس_وبسيرفير_احذف_هاندلير_فور_واتش` | `watchdog.observers.api.BaseObserver.remove_handler_for_watch` | دالة |
| `واتش_دوج_وبسيرفيرس_ابي_أساس_وبسيرفير_بدء` | `watchdog.observers.api.BaseObserver.start` | دالة |
| `واتش_دوج_وبسيرفيرس_ابي_أساس_وبسيرفير_ديسباتش_يفينتس` | `watchdog.observers.api.BaseObserver.dispatch_events` | دالة |
| `واتش_دوج_وبسيرفيرس_ابي_أساس_وبسيرفير_ستشيدول` | `watchdog.observers.api.BaseObserver.schedule` | دالة |
| `واتش_دوج_وبسيرفيرس_ابي_أساس_وبسيرفير_عند_ثريد_إيقاف` | `watchdog.observers.api.BaseObserver.on_thread_stop` | دالة |
| `واتش_دوج_وبسيرفيرس_ابي_أساس_وبسيرفير_ونستشيدول` | `watchdog.observers.api.BaseObserver.unschedule` | دالة |
| `واتش_دوج_وبسيرفيرس_ابي_أساس_وبسيرفير_ونستشيدول_كل` | `watchdog.observers.api.BaseObserver.unschedule_all` | دالة |
| `واتش_دوج_وبسيرفيرس_ابي_وبسيرفيد_واتش` | `watchdog.observers.api.ObservedWatch` | دالة |
| `واتش_دوج_وبسيرفيرس_ابي_يفينت_ديسباتشير` | `watchdog.observers.api.EventDispatcher` | دالة |
| `واتش_دوج_وبسيرفيرس_ابي_يفينت_ديسباتشير_إيقاف` | `watchdog.observers.api.EventDispatcher.stop` | دالة |
| `واتش_دوج_وبسيرفيرس_ابي_يفينت_ديسباتشير_ديسباتش_يفينتس` | `watchdog.observers.api.EventDispatcher.dispatch_events` | دالة |
| `واتش_دوج_وبسيرفيرس_ابي_يفينت_ديسباتشير_شغّل` | `watchdog.observers.api.EventDispatcher.run` | دالة |
| `واتش_دوج_وبسيرفيرس_ابي_يفينت_كويوي` | `watchdog.observers.api.EventQueue` | دالة |
| `واتش_دوج_وبسيرفيرس_ابي_يفينت_يميتير` | `watchdog.observers.api.EventEmitter` | دالة |
| `واتش_دوج_وبسيرفيرس_ابي_يفينت_يميتير_شغّل` | `watchdog.observers.api.EventEmitter.run` | دالة |
| `واتش_دوج_وبسيرفيرس_ابي_يفينت_يميتير_كويوي_يفينت` | `watchdog.observers.api.EventEmitter.queue_event` | دالة |
| `واتش_دوج_وبسيرفيرس_ابي_يفينت_يميتير_كويوي_يفينتس` | `watchdog.observers.api.EventEmitter.queue_events` | دالة |
| `واتش_دوج_وبسيرفيرس_بولينج_بولينج_وبسيرفير` | `watchdog.observers.polling.PollingObserver` | دالة |
| `واتش_دوج_وبسيرفيرس_بولينج_بولينج_وبسيرفير_VFS` | `watchdog.observers.polling.PollingObserverVFS` | دالة |
| `واتش_دوج_وبسيرفيرس_بولينج_بولينج_يميتير` | `watchdog.observers.polling.PollingEmitter` | دالة |
| `واتش_دوج_وبسيرفيرس_بولينج_بولينج_يميتير_عند_ثريد_بدء` | `watchdog.observers.polling.PollingEmitter.on_thread_start` | دالة |
| `واتش_دوج_وبسيرفيرس_بولينج_بولينج_يميتير_كويوي_يفينتس` | `watchdog.observers.polling.PollingEmitter.queue_events` | دالة |
| `واتش_دوج_وبسيرفيرس_وبسيرفير_نوع` | `watchdog.observers.ObserverType` | دالة |
| `واتش_وبسيرفيرس_ينوتيفي_بوفير_ينوتيفي_بوفير` | `watchdog.observers.inotify_buffer.InotifyBuffer` | دالة |
| `واتش_وبسيرفيرس_ينوتيفي_بوفير_ينوتيفي_بوفير_أغلق` | `watchdog.observers.inotify_buffer.InotifyBuffer.close` | دالة |
| `واتش_وبسيرفيرس_ينوتيفي_بوفير_ينوتيفي_بوفير_اقرأ_يفينت` | `watchdog.observers.inotify_buffer.InotifyBuffer.read_event` | دالة |
| `واتش_وبسيرفيرس_ينوتيفي_بوفير_ينوتيفي_بوفير_شغّل` | `watchdog.observers.inotify_buffer.InotifyBuffer.run` | دالة |
| `واتش_وبسيرفيرس_ينوتيفي_بوفير_ينوتيفي_بوفير_عند_ثريد_إيقاف` | `watchdog.observers.inotify_buffer.InotifyBuffer.on_thread_stop` | دالة |
| `واتش_وبسيرفيرس_ينوتيفي_ك_ينوتيفي` | `watchdog.observers.inotify_c.Inotify` | دالة |
| `واتش_وبسيرفيرس_ينوتيفي_ك_ينوتيفي_أضف_واتش` | `watchdog.observers.inotify_c.Inotify.add_watch` | دالة |
| `واتش_وبسيرفيرس_ينوتيفي_ك_ينوتيفي_أغلق` | `watchdog.observers.inotify_c.Inotify.close` | دالة |
| `واتش_وبسيرفيرس_ينوتيفي_ك_ينوتيفي_احذف_واتش` | `watchdog.observers.inotify_c.Inotify.remove_watch` | دالة |
| `واتش_وبسيرفيرس_ينوتيفي_ك_ينوتيفي_اقرأ_يفينتس` | `watchdog.observers.inotify_c.Inotify.read_events` | دالة |
| `واتش_وبسيرفيرس_ينوتيفي_ك_ينوتيفي_امسح_موف_ريكوردس` | `watchdog.observers.inotify_c.Inotify.clear_move_records` | دالة |
| `واتش_وبسيرفيرس_ينوتيفي_ك_ينوتيفي_ريميمبير_موف_فروم_يفينت` | `watchdog.observers.inotify_c.Inotify.remember_move_from_event` | دالة |
| `واتش_وبسيرفيرس_ينوتيفي_ك_ينوتيفي_ساورك_فور_موف` | `watchdog.observers.inotify_c.Inotify.source_for_move` | دالة |
| `واتش_دوج_وبسيرفيرس_ينوتيفي_ك_ينوتيفي_كونستانتس` | `watchdog.observers.inotify_c.InotifyConstants` | دالة |
| `واتش_دوج_وبسيرفيرس_ينوتيفي_ك_ينوتيفي_يفينت` | `watchdog.observers.inotify_c.InotifyEvent` | دالة |
| `واتش_دوج_وبسيرفيرس_ينوتيفي_ك_ينوتيفي_يفينت_ستروكت` | `watchdog.observers.inotify_c.InotifyEventStruct` | دالة |
| `واتش_دوج_وبسيرفيرس_ينوتيفي_ينوتيفي_فول_يميتير` | `watchdog.observers.inotify.InotifyFullEmitter` | دالة |
| `واتش_وبسيرفيرس_ينوتيفي_ينوتيفي_فول_يميتير_كويوي_يفينتس` | `watchdog.observers.inotify.InotifyFullEmitter.queue_events` | دالة |
| `واتش_دوج_وبسيرفيرس_ينوتيفي_ينوتيفي_وبسيرفير` | `watchdog.observers.inotify.InotifyObserver` | دالة |
| `واتش_دوج_وبسيرفيرس_ينوتيفي_ينوتيفي_يميتير` | `watchdog.observers.inotify.InotifyEmitter` | دالة |
| `واتش_دوج_وبسيرفيرس_ينوتيفي_ينوتيفي_يميتير_جلب_يفينت_ماسك_فروم_صفّي` | `watchdog.observers.inotify.InotifyEmitter.get_event_mask_from_filter` | دالة |
| `واتش_دوج_وبسيرفيرس_ينوتيفي_ينوتيفي_يميتير_عند_ثريد_إيقاف` | `watchdog.observers.inotify.InotifyEmitter.on_thread_stop` | دالة |
| `واتش_دوج_وبسيرفيرس_ينوتيفي_ينوتيفي_يميتير_عند_ثريد_بدء` | `watchdog.observers.inotify.InotifyEmitter.on_thread_start` | دالة |
| `واتش_دوج_وبسيرفيرس_ينوتيفي_ينوتيفي_يميتير_كويوي_يفينتس` | `watchdog.observers.inotify.InotifyEmitter.queue_events` | دالة |
| `واتش_دوج_وتيلس_أساس_ثريد` | `watchdog.utils.BaseThread` | دالة |
| `واتش_دوج_وتيلس_أساس_ثريد_إيقاف` | `watchdog.utils.BaseThread.stop` | دالة |
| `واتش_دوج_وتيلس_أساس_ثريد_بدء` | `watchdog.utils.BaseThread.start` | دالة |
| `واتش_دوج_وتيلس_أساس_ثريد_شاولد_كيب_رونينج` | `watchdog.utils.BaseThread.should_keep_running` | دالة |
| `واتش_دوج_وتيلس_أساس_ثريد_عند_ثريد_إيقاف` | `watchdog.utils.BaseThread.on_thread_stop` | دالة |
| `واتش_دوج_وتيلس_أساس_ثريد_عند_ثريد_بدء` | `watchdog.utils.BaseThread.on_thread_start` | دالة |
| `واتش_دوج_وتيلس_باتيرنس_صفّي_باثس` | `watchdog.utils.patterns.filter_paths` | دالة |
| `واتش_دوج_وتيلس_باتيرنس_طابق_أي_باثس` | `watchdog.utils.patterns.match_any_paths` | دالة |
| `واتش_دوج_وتيلس_بروسيس_واتشير_بروسيس_واتشير` | `watchdog.utils.process_watcher.ProcessWatcher` | دالة |
| `واتش_دوج_وتيلس_بروسيس_واتشير_بروسيس_واتشير_شغّل` | `watchdog.utils.process_watcher.ProcessWatcher.run` | دالة |
| `واتش_دوج_وتيلس_بريكس_سكيب_ريبيتس_كويوي` | `watchdog.utils.bricks.SkipRepeatsQueue` | دالة |
| `واتش_دوج_وتيلس_بريكس_سكيب_ريبيتس_كويوي_بوت` | `watchdog.utils.bricks.SkipRepeatsQueue.put` | دالة |
| `واتش_دوج_وتيلس_بلاتفورم_جلب_بلاتفورم_اسم` | `watchdog.utils.platform.get_platform_name` | دالة |
| `واتش_دوج_وتيلس_بلاتفورم_هل_بسد` | `watchdog.utils.platform.is_bsd` | دالة |
| `واتش_دوج_وتيلس_بلاتفورم_هل_داروين` | `watchdog.utils.platform.is_darwin` | دالة |
| `واتش_دوج_وتيلس_بلاتفورم_هل_لينوكس` | `watchdog.utils.platform.is_linux` | دالة |
| `واتش_دوج_وتيلس_بلاتفورم_هل_نوافذ` | `watchdog.utils.platform.is_windows` | دالة |
| `واتش_دوج_وتيلس_حمّل_كلاس` | `watchdog.utils.load_class` | دالة |
| `واتش_دوج_وتيلس_حمّل_مودول` | `watchdog.utils.load_module` | دالة |
| `واتش_دوج_وتيلس_ديرسنابشوت_ديريكتوري_سنابشوت` | `watchdog.utils.dirsnapshot.DirectorySnapshot` | دالة |
| `واتش_دوج_وتيلس_ديرسنابشوت_ديريكتوري_سنابشوت_حالة_معلومات` | `watchdog.utils.dirsnapshot.DirectorySnapshot.stat_info` | دالة |
| `واتش_دوج_وتيلس_ديرسنابشوت_ديريكتوري_سنابشوت_حجم` | `watchdog.utils.dirsnapshot.DirectorySnapshot.size` | دالة |
| `واتش_دوج_وتيلس_ديرسنابشوت_ديريكتوري_سنابشوت_ديف` | `watchdog.utils.dirsnapshot.DirectorySnapshotDiff` | دالة |
| `واتش_دوج_وتيلس_ديرسنابشوت_ديريكتوري_سنابشوت_متيم` | `watchdog.utils.dirsnapshot.DirectorySnapshot.mtime` | دالة |
| `واتش_دوج_وتيلس_ديرسنابشوت_ديريكتوري_سنابشوت_مسار` | `watchdog.utils.dirsnapshot.DirectorySnapshot.path` | دالة |
| `واتش_دوج_وتيلس_ديرسنابشوت_ديريكتوري_سنابشوت_والك` | `watchdog.utils.dirsnapshot.DirectorySnapshot.walk` | دالة |
| `واتش_دوج_وتيلس_ديرسنابشوت_ديريكتوري_سنابشوت_يسدير` | `watchdog.utils.dirsnapshot.DirectorySnapshot.isdir` | دالة |
| `واتش_دوج_وتيلس_ديرسنابشوت_ديريكتوري_سنابشوت_ينود` | `watchdog.utils.dirsnapshot.DirectorySnapshot.inode` | دالة |
| `واتش_دوج_وتيلس_ديرسنابشوت_يمبتي_ديريكتوري_سنابشوت` | `watchdog.utils.dirsnapshot.EmptyDirectorySnapshot` | دالة |
| `واتش_دوج_وتيلس_ديرسنابشوت_يمبتي_ديريكتوري_سنابشوت_مسار` | `watchdog.utils.dirsnapshot.EmptyDirectorySnapshot.path` | دالة |
| `واتش_دوج_وتيلس_ديليد_كويوي_ديليد_كويوي` | `watchdog.utils.delayed_queue.DelayedQueue` | دالة |
| `واتش_دوج_وتيلس_ديليد_كويوي_ديليد_كويوي_أغلق` | `watchdog.utils.delayed_queue.DelayedQueue.close` | دالة |
| `واتش_دوج_وتيلس_ديليد_كويوي_ديليد_كويوي_احذف` | `watchdog.utils.delayed_queue.DelayedQueue.remove` | دالة |
| `واتش_دوج_وتيلس_ديليد_كويوي_ديليد_كويوي_بوت` | `watchdog.utils.delayed_queue.DelayedQueue.put` | دالة |
| `واتش_دوج_وتيلس_ديليد_كويوي_ديليد_كويوي_جلب` | `watchdog.utils.delayed_queue.DelayedQueue.get` | دالة |
| `واتش_دوج_وتيلس_واتشدوج_شوتدون_خطأ` | `watchdog.utils.WatchdogShutdownError` | دالة |
| `واتش_دوج_وتيلس_ونسوبورتيد_ليبك_خطأ` | `watchdog.utils.UnsupportedLibcError` | دالة |
| `واتش_دوج_وتيلس_يتشو_فورمات_ارج_قيمة` | `watchdog.utils.echo.format_arg_value` | دالة |
| `واتش_دوج_وتيلس_يتشو_يتشو` | `watchdog.utils.echo.echo` | دالة |
| `واتش_دوج_وتيلس_يفينت_ديباونسير_يفينت_ديباونسير` | `watchdog.utils.event_debouncer.EventDebouncer` | دالة |
| `واتش_دوج_وتيلس_يفينت_ديباونسير_يفينت_ديباونسير_إيقاف` | `watchdog.utils.event_debouncer.EventDebouncer.stop` | دالة |
| `واتش_دوج_وتيلس_يفينت_ديباونسير_يفينت_ديباونسير_شغّل` | `watchdog.utils.event_debouncer.EventDebouncer.run` | دالة |
| `واتش_دوج_وتيلس_يفينت_ديباونسير_يفينت_ديباونسير_هاندل_يفينت` | `watchdog.utils.event_debouncer.EventDebouncer.handle_event` | دالة |
| `واتش_دوج_يفينتس_باتيرن_ماتشينج_يفينت_هاندلير` | `watchdog.events.PatternMatchingEventHandler` | دالة |
| `واتش_يفينتس_باتيرن_ماتشينج_يفينت_هاندلير_ديسباتش` | `watchdog.events.PatternMatchingEventHandler.dispatch` | دالة |
| `واتش_دوج_يفينتس_تسجيل_يفينت_هاندلير` | `watchdog.events.LoggingEventHandler` | دالة |
| `واتش_دوج_يفينتس_تسجيل_يفينت_هاندلير_عند_ديليتيد` | `watchdog.events.LoggingEventHandler.on_deleted` | دالة |
| `واتش_دوج_يفينتس_تسجيل_يفينت_هاندلير_عند_كريتيد` | `watchdog.events.LoggingEventHandler.on_created` | دالة |
| `واتش_دوج_يفينتس_تسجيل_يفينت_هاندلير_عند_كلوسيد` | `watchdog.events.LoggingEventHandler.on_closed` | دالة |
| `واتش_دوج_يفينتس_تسجيل_يفينت_هاندلير_عند_كلوسيد_نو_اكتب` | `watchdog.events.LoggingEventHandler.on_closed_no_write` | دالة |
| `واتش_دوج_يفينتس_تسجيل_يفينت_هاندلير_عند_موديفيد` | `watchdog.events.LoggingEventHandler.on_modified` | دالة |
| `واتش_دوج_يفينتس_تسجيل_يفينت_هاندلير_عند_موفيد` | `watchdog.events.LoggingEventHandler.on_moved` | دالة |
| `واتش_دوج_يفينتس_تسجيل_يفينت_هاندلير_عند_وبينيد` | `watchdog.events.LoggingEventHandler.on_opened` | دالة |
| `واتش_دوج_يفينتس_جينيرات_سوب_كريتيد_يفينتس` | `watchdog.events.generate_sub_created_events` | دالة |
| `واتش_دوج_يفينتس_جينيرات_سوب_موفيد_يفينتس` | `watchdog.events.generate_sub_moved_events` | دالة |
| `واتش_دوج_يفينتس_دير_ديليتيد_يفينت` | `watchdog.events.DirDeletedEvent` | دالة |
| `واتش_دوج_يفينتس_دير_كريتيد_يفينت` | `watchdog.events.DirCreatedEvent` | دالة |
| `واتش_دوج_يفينتس_دير_موديفيد_يفينت` | `watchdog.events.DirModifiedEvent` | دالة |
| `واتش_دوج_يفينتس_دير_موفيد_يفينت` | `watchdog.events.DirMovedEvent` | دالة |
| `واتش_دوج_يفينتس_ريجيكس_ماتشينج_يفينت_هاندلير` | `watchdog.events.RegexMatchingEventHandler` | دالة |
| `واتش_يفينتس_ريجيكس_ماتشينج_يفينت_هاندلير_ديسباتش` | `watchdog.events.RegexMatchingEventHandler.dispatch` | دالة |
| `واتش_دوج_يفينتس_ملف_ديليتيد_يفينت` | `watchdog.events.FileDeletedEvent` | دالة |
| `واتش_دوج_يفينتس_ملف_سيستيم_موفيد_يفينت` | `watchdog.events.FileSystemMovedEvent` | دالة |
| `واتش_دوج_يفينتس_ملف_سيستيم_يفينت` | `watchdog.events.FileSystemEvent` | دالة |
| `واتش_دوج_يفينتس_ملف_سيستيم_يفينت_هاندلير` | `watchdog.events.FileSystemEventHandler` | دالة |
| `واتش_دوج_يفينتس_ملف_سيستيم_يفينت_هاندلير_ديسباتش` | `watchdog.events.FileSystemEventHandler.dispatch` | دالة |
| `واتش_دوج_يفينتس_ملف_سيستيم_يفينت_هاندلير_عند_أي_يفينت` | `watchdog.events.FileSystemEventHandler.on_any_event` | دالة |
| `واتش_دوج_يفينتس_ملف_سيستيم_يفينت_هاندلير_عند_ديليتيد` | `watchdog.events.FileSystemEventHandler.on_deleted` | دالة |
| `واتش_دوج_يفينتس_ملف_سيستيم_يفينت_هاندلير_عند_كريتيد` | `watchdog.events.FileSystemEventHandler.on_created` | دالة |
| `واتش_دوج_يفينتس_ملف_سيستيم_يفينت_هاندلير_عند_كلوسيد` | `watchdog.events.FileSystemEventHandler.on_closed` | دالة |
| `واتش_دوج_يفينتس_ملف_سيستيم_يفينت_هاندلير_عند_كلوسيد_نو_اكتب` | `watchdog.events.FileSystemEventHandler.on_closed_no_write` | دالة |
| `واتش_دوج_يفينتس_ملف_سيستيم_يفينت_هاندلير_عند_موديفيد` | `watchdog.events.FileSystemEventHandler.on_modified` | دالة |
| `واتش_دوج_يفينتس_ملف_سيستيم_يفينت_هاندلير_عند_موفيد` | `watchdog.events.FileSystemEventHandler.on_moved` | دالة |
| `واتش_دوج_يفينتس_ملف_سيستيم_يفينت_هاندلير_عند_وبينيد` | `watchdog.events.FileSystemEventHandler.on_opened` | دالة |
| `واتش_دوج_يفينتس_ملف_كريتيد_يفينت` | `watchdog.events.FileCreatedEvent` | دالة |
| `واتش_دوج_يفينتس_ملف_كلوسيد_نو_اكتب_يفينت` | `watchdog.events.FileClosedNoWriteEvent` | دالة |
| `واتش_دوج_يفينتس_ملف_كلوسيد_يفينت` | `watchdog.events.FileClosedEvent` | دالة |
| `واتش_دوج_يفينتس_ملف_موديفيد_يفينت` | `watchdog.events.FileModifiedEvent` | دالة |
| `واتش_دوج_يفينتس_ملف_موفيد_يفينت` | `watchdog.events.FileMovedEvent` | دالة |
| `واتش_دوج_يفينتس_ملف_وبينيد_يفينت` | `watchdog.events.FileOpenedEvent` | دالة |
| `واتش_دوج_تريكس_EVENT_TYPE_كلوسيد_NO_WRITE` | `watchdog.tricks.EVENT_TYPE_CLOSED_NO_WRITE` | ثابت |
| `واتش_دوج_تريكس_EVENT_TYPE_وبينيد` | `watchdog.tricks.EVENT_TYPE_OPENED` | ثابت |
| `واتش_دوج_فيرسيون_فيرسيون_BUILD` | `watchdog.version.VERSION_BUILD` | ثابت |
| `واتش_دوج_فيرسيون_فيرسيون_MAJOR` | `watchdog.version.VERSION_MAJOR` | ثابت |
| `واتش_دوج_فيرسيون_فيرسيون_MINOR` | `watchdog.version.VERSION_MINOR` | ثابت |
| `واتش_دوج_فيرسيون_فيرسيون_نص` | `watchdog.version.VERSION_STRING` | ثابت |
| `واتش_دوج_واتشميدو_TYPE_تشيكينج` | `watchdog.watchmedo.TYPE_CHECKING` | ثابت |
| `واتش_دوج_واتشميدو_إعداد_KEY_بيثون_PATH` | `watchdog.watchmedo.CONFIG_KEY_PYTHON_PATH` | ثابت |
| `واتش_دوج_واتشميدو_إعداد_KEY_تريكس` | `watchdog.watchmedo.CONFIG_KEY_TRICKS` | ثابت |
| `واتش_دوج_واتشميدو_فيرسيون_نص` | `watchdog.watchmedo.VERSION_STRING` | ثابت |
| `واتش_دوج_وبسيرفيرس_TYPE_تشيكينج` | `watchdog.observers.TYPE_CHECKING` | ثابت |
| `واتش_دوج_وبسيرفيرس_ابي_TYPE_تشيكينج` | `watchdog.observers.api.TYPE_CHECKING` | ثابت |
| `واتش_دوج_وبسيرفيرس_ابي_افتراضي_وبسيرفير_مهلة` | `watchdog.observers.api.DEFAULT_OBSERVER_TIMEOUT` | ثابت |
| `واتش_دوج_وبسيرفيرس_ابي_افتراضي_يميتير_مهلة` | `watchdog.observers.api.DEFAULT_EMITTER_TIMEOUT` | ثابت |
| `واتش_دوج_وبسيرفيرس_بولينج_TYPE_تشيكينج` | `watchdog.observers.polling.TYPE_CHECKING` | ثابت |
| `واتش_دوج_وبسيرفيرس_بولينج_افتراضي_وبسيرفير_مهلة` | `watchdog.observers.polling.DEFAULT_OBSERVER_TIMEOUT` | ثابت |
| `واتش_دوج_وبسيرفيرس_بولينج_افتراضي_يميتير_مهلة` | `watchdog.observers.polling.DEFAULT_EMITTER_TIMEOUT` | ثابت |
| `واتش_دوج_وبسيرفيرس_ينوتيفي_TYPE_تشيكينج` | `watchdog.observers.inotify.TYPE_CHECKING` | ثابت |
| `واتش_دوج_وبسيرفيرس_ينوتيفي_افتراضي_وبسيرفير_مهلة` | `watchdog.observers.inotify.DEFAULT_OBSERVER_TIMEOUT` | ثابت |
| `واتش_دوج_وبسيرفيرس_ينوتيفي_افتراضي_يميتير_مهلة` | `watchdog.observers.inotify.DEFAULT_EMITTER_TIMEOUT` | ثابت |
| `واتش_دوج_وبسيرفيرس_ينوتيفي_ك_EVENT_SIZE` | `watchdog.observers.inotify_c.EVENT_SIZE` | ثابت |
| `واتش_دوج_وبسيرفيرس_ينوتيفي_ك_TYPE_تشيكينج` | `watchdog.observers.inotify_c.TYPE_CHECKING` | ثابت |
| `واتش_دوج_وبسيرفيرس_ينوتيفي_ك_افتراضي_EVENT_بوفير_SIZE` | `watchdog.observers.inotify_c.DEFAULT_EVENT_BUFFER_SIZE` | ثابت |
| `واتش_دوج_وبسيرفيرس_ينوتيفي_ك_افتراضي_NUM_يفينتس` | `watchdog.observers.inotify_c.DEFAULT_NUM_EVENTS` | ثابت |
| `واتش_دوج_وبسيرفيرس_ينوتيفي_ك_واتشدوج_ALL_يفينتس` | `watchdog.observers.inotify_c.WATCHDOG_ALL_EVENTS` | ثابت |
| `واتش_دوج_وبسيرفيرس_ينوتيفي_ك_ينوتيفي_كونستانتس_IN_ALL_يفينتس` | `watchdog.observers.inotify_c.InotifyConstants.IN_ALL_EVENTS` | ثابت |
| `واتش_دوج_وبسيرفيرس_ينوتيفي_ك_ينوتيفي_كونستانتس_IN_CLOSE_WRITE` | `watchdog.observers.inotify_c.InotifyConstants.IN_CLOSE_WRITE` | ثابت |
| `واتش_دوج_وبسيرفيرس_ينوتيفي_ك_ينوتيفي_كونستانتس_IN_CLOSE_نوريت` | `watchdog.observers.inotify_c.InotifyConstants.IN_CLOSE_NOWRITE` | ثابت |
| `واتش_دوج_وبسيرفيرس_ينوتيفي_ك_ينوتيفي_كونستانتس_IN_DONT_فولو` | `watchdog.observers.inotify_c.InotifyConstants.IN_DONT_FOLLOW` | ثابت |
| `واتش_دوج_وبسيرفيرس_ينوتيفي_ك_ينوتيفي_كونستانتس_IN_EXCL_ونلينك` | `watchdog.observers.inotify_c.InotifyConstants.IN_EXCL_UNLINK` | ثابت |
| `واتش_دوج_وبسيرفيرس_ينوتيفي_ك_ينوتيفي_كونستانتس_IN_ISDIR` | `watchdog.observers.inotify_c.InotifyConstants.IN_ISDIR` | ثابت |
| `واتش_دوج_وبسيرفيرس_ينوتيفي_ك_ينوتيفي_كونستانتس_IN_MASK_ADD` | `watchdog.observers.inotify_c.InotifyConstants.IN_MASK_ADD` | ثابت |
| `واتش_دوج_وبسيرفيرس_ينوتيفي_ك_ينوتيفي_كونستانتس_IN_MOVE` | `watchdog.observers.inotify_c.InotifyConstants.IN_MOVE` | ثابت |
| `واتش_دوج_وبسيرفيرس_ينوتيفي_ك_ينوتيفي_كونستانتس_IN_MOVED_FROM` | `watchdog.observers.inotify_c.InotifyConstants.IN_MOVED_FROM` | ثابت |
| `واتش_دوج_وبسيرفيرس_ينوتيفي_ك_ينوتيفي_كونستانتس_IN_MOVED_TO` | `watchdog.observers.inotify_c.InotifyConstants.IN_MOVED_TO` | ثابت |
| `واتش_دوج_وبسيرفيرس_ينوتيفي_ك_ينوتيفي_كونستانتس_IN_MOVE_SELF` | `watchdog.observers.inotify_c.InotifyConstants.IN_MOVE_SELF` | ثابت |
| `واتش_دوج_وبسيرفيرس_ينوتيفي_ك_ينوتيفي_كونستانتس_IN_OPEN` | `watchdog.observers.inotify_c.InotifyConstants.IN_OPEN` | ثابت |
| `واتش_دوج_وبسيرفيرس_ينوتيفي_ك_ينوتيفي_كونستانتس_IN_Q_وفيرفلو` | `watchdog.observers.inotify_c.InotifyConstants.IN_Q_OVERFLOW` | ثابت |
| `واتش_دوج_وبسيرفيرس_ينوتيفي_ك_ينوتيفي_كونستانتس_IN_إنشاء` | `watchdog.observers.inotify_c.InotifyConstants.IN_CREATE` | ثابت |
| `واتش_دوج_وبسيرفيرس_ينوتيفي_ك_ينوتيفي_كونستانتس_IN_اتريب` | `watchdog.observers.inotify_c.InotifyConstants.IN_ATTRIB` | ثابت |
| `واتش_دوج_وبسيرفيرس_ينوتيفي_ك_ينوتيفي_كونستانتس_IN_احذف` | `watchdog.observers.inotify_c.InotifyConstants.IN_DELETE` | ثابت |
| `واتش_دوج_وبسيرفيرس_ينوتيفي_ك_ينوتيفي_كونستانتس_IN_احذف_SELF` | `watchdog.observers.inotify_c.InotifyConstants.IN_DELETE_SELF` | ثابت |
| `واتش_دوج_وبسيرفيرس_ينوتيفي_ك_ينوتيفي_كونستانتس_IN_اكسيس` | `watchdog.observers.inotify_c.InotifyConstants.IN_ACCESS` | ثابت |
| `واتش_دوج_وبسيرفيرس_ينوتيفي_ك_ينوتيفي_كونستانتس_IN_كلويكسيك` | `watchdog.observers.inotify_c.InotifyConstants.IN_CLOEXEC` | ثابت |
| `واتش_دوج_وبسيرفيرس_ينوتيفي_ك_ينوتيفي_كونستانتس_IN_موديفي` | `watchdog.observers.inotify_c.InotifyConstants.IN_MODIFY` | ثابت |
| `واتش_دوج_وبسيرفيرس_ينوتيفي_ك_ينوتيفي_كونستانتس_IN_نونبلوك` | `watchdog.observers.inotify_c.InotifyConstants.IN_NONBLOCK` | ثابت |
| `واتش_دوج_وبسيرفيرس_ينوتيفي_ك_ينوتيفي_كونستانتس_IN_ونليدير` | `watchdog.observers.inotify_c.InotifyConstants.IN_ONLYDIR` | ثابت |
| `واتش_دوج_وبسيرفيرس_ينوتيفي_ك_ينوتيفي_كونستانتس_IN_ونماونت` | `watchdog.observers.inotify_c.InotifyConstants.IN_UNMOUNT` | ثابت |
| `واتش_دوج_وبسيرفيرس_ينوتيفي_ك_ينوتيفي_كونستانتس_IN_ونيشوت` | `watchdog.observers.inotify_c.InotifyConstants.IN_ONESHOT` | ثابت |
| `واتش_دوج_وبسيرفيرس_ينوتيفي_ك_ينوتيفي_كونستانتس_IN_يجنوريد` | `watchdog.observers.inotify_c.InotifyConstants.IN_IGNORED` | ثابت |
| `واتش_دوج_وتيلس_TYPE_تشيكينج` | `watchdog.utils.TYPE_CHECKING` | ثابت |
| `واتش_دوج_وتيلس_باتيرنس_TYPE_تشيكينج` | `watchdog.utils.patterns.TYPE_CHECKING` | ثابت |
| `واتش_دوج_وتيلس_بروسيس_واتشير_TYPE_تشيكينج` | `watchdog.utils.process_watcher.TYPE_CHECKING` | ثابت |
| `واتش_دوج_وتيلس_بريكس_TYPE_تشيكينج` | `watchdog.utils.bricks.TYPE_CHECKING` | ثابت |
| `واتش_دوج_وتيلس_بلاتفورم_بلاتفورم_BSD` | `watchdog.utils.platform.PLATFORM_BSD` | ثابت |
| `واتش_دوج_وتيلس_بلاتفورم_بلاتفورم_LINUX` | `watchdog.utils.platform.PLATFORM_LINUX` | ثابت |
| `واتش_دوج_وتيلس_بلاتفورم_بلاتفورم_داروين` | `watchdog.utils.platform.PLATFORM_DARWIN` | ثابت |
| `واتش_دوج_وتيلس_بلاتفورم_بلاتفورم_نوافذ` | `watchdog.utils.platform.PLATFORM_WINDOWS` | ثابت |
| `واتش_دوج_وتيلس_بلاتفورم_بلاتفورم_ونكنون` | `watchdog.utils.platform.PLATFORM_UNKNOWN` | ثابت |
| `واتش_دوج_وتيلس_ديرسنابشوت_TYPE_تشيكينج` | `watchdog.utils.dirsnapshot.TYPE_CHECKING` | ثابت |
| `واتش_دوج_وتيلس_يتشو_TYPE_تشيكينج` | `watchdog.utils.echo.TYPE_CHECKING` | ثابت |
| `واتش_دوج_وتيلس_يفينت_ديباونسير_TYPE_تشيكينج` | `watchdog.utils.event_debouncer.TYPE_CHECKING` | ثابت |
| `واتش_دوج_يفينتس_EVENT_TYPE_MOVED` | `watchdog.events.EVENT_TYPE_MOVED` | ثابت |
| `واتش_دوج_يفينتس_EVENT_TYPE_ديليتيد` | `watchdog.events.EVENT_TYPE_DELETED` | ثابت |
| `واتش_دوج_يفينتس_EVENT_TYPE_كريتيد` | `watchdog.events.EVENT_TYPE_CREATED` | ثابت |
| `واتش_دوج_يفينتس_EVENT_TYPE_كلوسيد` | `watchdog.events.EVENT_TYPE_CLOSED` | ثابت |
| `واتش_دوج_يفينتس_EVENT_TYPE_كلوسيد_NO_WRITE` | `watchdog.events.EVENT_TYPE_CLOSED_NO_WRITE` | ثابت |
| `واتش_دوج_يفينتس_EVENT_TYPE_موديفيد` | `watchdog.events.EVENT_TYPE_MODIFIED` | ثابت |
| `واتش_دوج_يفينتس_EVENT_TYPE_وبينيد` | `watchdog.events.EVENT_TYPE_OPENED` | ثابت |
| `واتش_دوج_يفينتس_TYPE_تشيكينج` | `watchdog.events.TYPE_CHECKING` | ثابت |
