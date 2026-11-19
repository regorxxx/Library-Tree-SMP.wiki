As noted on the [ installation page](./Installation), both **[Spider Monkey Panel](https://theqwertiest.github.io/foo_spider_monkey_panel/)** and **[JSplitter](https://github.com/dima-lur/jsplitter)** components are compatible. JSplitter is recommended to use all available features.

A few notes about these components:
* Both SMP and JSplitter supports x86 and x64 architectures.
  * **JSplitter x86 (foobar2000 v1.6.x & v2.x) or x64 (foobar2000 v2.x): [Github](https://github.com/dima-lur/jsplitter), [foobar2000.club](https://foobar2000.club/forum/viewtopic.php?t=6378) or [Hydrogenaudio forum](https://hydrogenaud.io/index.php/topic,126743.0.html)** -_RECOMMENDED_-
  * SMP x86 (foobar2000 v2.x): [GitHub](https://github.com/marc2k3/spider-monkey-panel-x86) or [Hydrogenaudio forum](https://hydrogenaudio.org/index.php/topic,116669.new.html#new)
  * SMP x64 (foobar2000 v2.x): [GitHub](https://github.com/dima-lur/spider-monkey-panel-x64) -only [1.7.26.1.26](https://github.com/dima-lur/spider-monkey-panel-x64/releases/tag/1.7.26.1.26) supported-
  * SMP x86 (foobar2000 v1.6.x): [GitHub](https://github.com/regorxxx/foobar2000-assets/raw/main/Spider%20Monkey%20Panel/foo_spider_monkey_panel-v1.6.1-mod.fb2k-component)
* To simplify, JSplitter can be considered a component merging a Splitter element + SMP panel within the same UI panel. As splitter, it may contain multiple child panels. People with some kind of JS knowledge or advanced UI needs will surely prefer tinkering with JSplitter.
* In SMP there is only a panel/window per 'script host'. 
* In JSplitter there is a 'background panel' which can host a script file/package. And also may contain multiple floating windows within it (usually hosting other kind of panels, but it's also possible to have multiple JSplitter windows recursively added as shown below).

![image](https://github.com/user-attachments/assets/c6fa2db5-c7f1-4aa3-a055-cce53f786920)
* All existing SMP scripts until 2024 are 100% compatible with both components. Note the opposite is not true, i.e. scripts built for JSplitter with new features will not work backwards.
* JSplitter introduces a lot of new features, D2D drawing and improvements to memory management.
* Both may be installed and actively used at the same time on a foobar2000 instance. This also applies to any other JS component, like JSP3.
* JSplitter uses a more modern JS engine than SMP so some performance improvements may be expected.
* Installation steps and paths are exactly the same on both components.
* Each one has its own settings at the advanced preferences window, its own package repository, etc.

![image](https://github.com/user-attachments/assets/9c7adff6-e255-4b92-9429-dff61cbce75d)
* Panel's properties from both components are interchangeable. i.e. They can be exported and/or imported in both of them. This may be used to create backups or to transition from one component to the other -when replacing panels- without losing any setting.

![image](https://github.com/user-attachments/assets/53cb28c4-e40f-4d29-a9f9-121db37f2431)