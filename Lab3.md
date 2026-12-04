# Lab 3 Solutions: Processes, Jobs and Scripts

Name: anfel kenioua Group: 1  Date: 4.12 . 2026
---

## Part 0: Revision and Setup

### Question 1
**Question:** Write the word `hi` into a new file named `a.txt`.

**الحل:**
```bash
echo hi > a.txt
```
الرمز `>` ينشئ الملف إذا لم يكن موجودًا، ويكتب داخله النص. وإذا كان الملف موجودًا فإنه يستبدل محتواه.

### Question 2
**Question:** Add the word `bye` to the end of `a.txt`.

**الحل:**
```bash
echo bye >> a.txt
```
الرمز `>>` يضيف النص إلى نهاية الملف دون حذف المحتوى السابق.

### Question 3
**Question:** Count how many lines in `log.txt` contain `ERROR`, using one command.

**الحل:**
```bash
grep -c "ERROR" log.txt
```
الخيار `-c` يعرض عدد الأسطر المطابقة.

### Question 4
**Question:** Make `run.sh` executable, then run it.

**الحل:**
```bash
chmod +x run.sh
./run.sh
```
الأمر `chmod +x` يضيف صلاحية التنفيذ، و`./run.sh` يشغّل الملف الموجود في المجلد الحالي.

### Question 5
**Question:** Show how many items are in `/etc` using a pipe.

**الحل:**
```bash
ls /etc | wc -l
```
الأمر `ls /etc` يعرض العناصر، والرمز `|` يمرّر الناتج إلى `wc -l` الذي يحسب عدد الأسطر.

---

## Part 1: Process Lifecycle

### Question 1
**Question:** In the `ps -f` output, how does the `PPID` of the `ps` command compare with the `PID` of your shell?

**الحل:**
`PID` هو رقم العملية نفسها، و`PPID` هو رقم العملية الأب. في العادة، تكون قيمة `PPID` الخاصة بعملية `ps` مساوية لقيمة `PID` الخاصة بالـ Shell الذي شغّل الأمر `ps`.

### Question 2
**Question:** Which program has PID 1 on Ubuntu?

**الحل:**
البرنامج هو `systemd`، وهو مدير النظام والخدمات الذي يبدأ مبكرًا أثناء إقلاع Linux. وقد يظهر باسم `init` في بعض الأنظمة أو الإصدارات.

### Question 3
**Question:** What do we call a process that has finished but whose parent has not yet read its exit status? Which letter represents it?

**الحل:**
تسمى **عملية زومبي (Zombie Process)**، ويرمز إلى حالتها بالحرف `Z`.

### Question 4
**Question:** What does state `S` mean, and why are most processes in this state?

**الحل:**
الحرف `S` يعني **النوم القابل للمقاطعة (Interruptible Sleep)**؛ أي إن العملية تنتظر حدثًا أو موردًا، مثل وصول بيانات. تكون أغلب العمليات في هذه الحالة لأنها لا تنفّذ عملًا باستمرار، بل تنتظر عند عدم حاجتها إلى المعالج.

---

## Part 2: Watching Processes with ps, top and htop

### Question 1
**Question:** Which command lists the processes of all users with their CPU and memory usage?

**الحل:**
```bash
ps aux
```
يعرض العمليات التابعة لجميع المستخدمين، مع معلومات منها استعمال المعالج والذاكرة.

### Question 2
**Question:** Which column of `ps aux` shows the process state?

**الحل:**
العمود هو `STAT`.

### Question 3
**Question:** Why does `ps aux | grep sleep` also show a line for `grep`?

**الحل:**
لأن أمر `grep sleep` نفسه يحتوي على الكلمة `sleep` في سطر الأوامر، ولذلك يمكن أن يطابق البحث ويظهر ضمن النتيجة.

### Question 4
**Question:** In the `Tasks` line of `top` on your machine, how many processes are running, sleeping, stopped, and zombie?

**الحل:**
لا يوجد رقم ثابت؛ فالعدد يختلف حسب العمليات التي تعمل على الجهاز في تلك اللحظة. شغّل:
```bash
top
```
ثم اقرأ سطر `Tasks` في أعلى الشاشة، وسجّل أعداد `running` و`sleeping` و`stopped` و`zombie` كما تظهر عندك. للخروج اضغط `q`.

### Question 5
**Question:** Which key sorts `top` by memory? Which key quits it?

**الحل:**
- الترتيب حسب الذاكرة: اضغط `M`.
- الخروج من `top`: اضغط `q`.

### Question 6
**Question:** Which `htop` key shows the tree of parents and children? Which key quits?

**الحل:**
- عرض شجرة العمليات: `F5`.
- الخروج من `htop`: `F10` أو `q`.

### Question 7
**Question:** Name two things `htop` offers that plain `top` does not show at first glance.

**الحل:**
1. يعرض العمليات في شكل شجرة توضح علاقة العملية الأب بالعمليات الأبناء.
2. يوفّر واجهة تفاعلية ملوّنة تسهّل البحث عن العمليات واختيارها وإدارتها.

---

## Part 3: Job Control

### Question 1
**Question:** What does `&` at the end of a command do?

**الحل:**
يشغّل الأمر في الخلفية (Background)، فيرجع سطر الأوامر إلى المستخدم دون انتظار انتهاء الأمر.

**مثال:**
```bash
sleep 100 &
```

### Question 2
**Question:** What is the difference between `Ctrl+C` and `Ctrl+Z`?

**الحل:**
- `Ctrl+C`: يرسل إشارة مقاطعة `SIGINT` إلى العملية التي تعمل في الواجهة، وغالبًا يؤدي إلى إنهائها.
- `Ctrl+Z`: يرسل إشارة إيقاف مؤقت `SIGTSTP`، فيعلّق العملية بدل إنهائها.

### Question 3
**Question:** Which state letter does `ps` show for a job stopped with `Ctrl+Z`?

**الحل:**
الحرف هو `T`، ويعني أن العملية متوقفة (Stopped).

### Question 4
**Question:** Which command resumes stopped job number 2 in the background?

**الحل:**
```bash
bg %2
```

### Question 5
**Question:** How do you terminate job number 3?

**الحل:**
```bash
kill %3
```
يرسل الأمر إشارة الإنهاء الافتراضية `SIGTERM` إلى المهمة رقم 3. إذا لم تستجب، يمكن استعمال `kill -9 %3` كحل أخير.

### Question 6
**Question:** While `yes > /dev/null` runs, which process is at the top of `top`, and about how much `%CPU` does it use?

**الحل:**
العملية هي `yes`، لأنها تكتب باستمرار، لكن ناتجها يُوجَّه إلى `/dev/null`. تستعمل عادةً قرابة `100%` من نواة معالج واحدة، وقد تختلف النسبة حسب الجهاز وطريقة عرض `top`.

---

## Part 4: Automate It

### Question 1
**Question:** Why does `name = "Ali"` fail, while `name="Ali"` works?

**الحل:**
لأن Bash لا يسمح بوجود فراغات حول علامة المساواة عند إسناد قيمة إلى متغير. الصيغة الصحيحة هي:
```bash
name="Ali"
```
أما `name = "Ali"` فيتعامل معها Bash على أنها محاولة تشغيل أمر اسمه `name`.

### Question 2
**Question:** What does `$1` contain when you run `./greet.sh Sara`?

**الحل:**
يحتوي على أول وسيط (Argument) أُرسل إلى السكربت، أي:
```text
Sara
```

### Question 3
**Question:** What does `$(date +%H:%M)` do?

**الحل:**
ينفّذ الأمر `date +%H:%M` ويضع مكانه نتيجته. يعرض الوقت الحالي بصيغة الساعة والدقيقة، مثل `14:35`.

### Question 4
**Question:** What does `echo $?` print after a successful command? What does it print after `pgrep -x nosuchproc` if no process has that name?

**الحل:**
- بعد أمر ناجح: `0`.
- بعد `pgrep -x nosuchproc` إذا لم يجد عملية بهذا الاسم: `1`.

المتغير `$?` يحتوي على رمز الخروج (Exit Status) للأمر السابق مباشرة.

### Question 5
**Question:** Which command shows free disk space in human-readable units?

**الحل:**
```bash
df -h
```
الخيار `-h` يعرض الأحجام بصيغ سهلة القراءة مثل KB وMB وGB.

### Question 6
**Question:** Which command creates a compressed archive named `backup.tar.gz` of the `data` folder?

**الحل:**
```bash
tar -czf backup.tar.gz data/
```
- `c`: إنشاء أرشيف.
- `z`: استعمال ضغط gzip.
- `f`: تحديد اسم ملف الأرشيف.

### Question 7
**Question:** Which command lists the contents of `backup.tar.gz` without extracting it?

**الحل:**
```bash
tar -tzf backup.tar.gz
```
الخيار `t` يعرض قائمة الملفات داخل الأرشيف دون استخراجها.

---

## Part 5: Mini Challenge

### Task 1
**Task:** Start two background jobs: `sleep 500` and `yes > /dev/null`. Check them with `jobs`.

**الحل:**
```bash
sleep 500 &
yes > /dev/null &
jobs
```
يعرض الأمر `jobs` المهام التي بدأها المستخدم من جلسة الطرفية الحالية. قد تختلف أرقام المهام حسب الجلسة.

### Task 2
**Task:** Use `ps` to find the PID and state letter of the `yes` process.

**الحل:**
```bash
ps -C yes -o pid=,stat=
```
يعرض الأمر رقم العملية `PID` وحالتها `STAT`. سجّل القيم التي تظهر على جهازك.

### Task 3
**Task:** Run `./monitor.sh yes` and write what it prints.

**الحل:**
```bash
./monitor.sh yes
```
يجب تشغيل السكربت الموجود في ملف المختبر. لا يمكن تحديد النص الناتج دون معرفة محتوى `monitor.sh` وحالة العمليات وقت التشغيل؛ اكتب النتيجة التي تظهر في طرفيتك.

### Task 4
**Task:** Bring `yes` to the foreground, suspend it with `Ctrl+Z`, check that its state is now `T`, then send it back to the background with `bg`.

**الحل:**
إذا كان رقم المهمة هو `2` مثلًا:
```bash
fg %2
```
بعدها اضغط `Ctrl+Z`، ثم نفّذ:
```bash
ps -C yes -o pid=,stat=
bg %2
```
إذا كان رقم المهمة عندك مختلفًا، استعمل الرقم الذي يظهر في نتيجة `jobs`.

### Task 5
**Task:** Kill both jobs. Prove they are gone using `jobs` and `./monitor.sh yes`.

**الحل:**
استعمل أرقام المهام الفعلية التي تظهر عندك في `jobs`. مثال إذا كانتا `1` و`2`:
```bash
kill %1 %2
jobs
./monitor.sh yes
```
إذا بقيت مهمة لا تستجيب، تحقّق من رقمها ثم يمكنك استعمال `kill -9 %رقم_المهمة` عند الضرورة. يجب أن تختفي العمليات بعد إنهائها.

---

## Homework: Process Detective

### Question 1
**Question:** Run `echo $$` and `echo $PPID`. Then run `ps -p $PPID -o comm=` and write the name of your shell's parent.

**الحل:**
```bash
echo $$
echo $PPID
ps -p "$PPID" -o comm=
```
- `$$`: يعرض PID الخاص بالـ Shell الحالي.
- `$PPID`: يعرض PID الخاص بالعملية الأب للـ Shell.
- الأمر الأخير يعرض اسم العملية التي يملك رقمها `$PPID`. اكتب الاسم الذي يظهر عندك، لأنه يختلف حسب الطرفية والبيئة.

### Question 2
**Question:** Run `ps aux --sort=-%mem | head -n 6`. Write the names of the 5 processes that use the most memory.

**الحل:**
```bash
ps aux --sort=-%mem | head -n 6
```
يعرض السطر الأول عناوين الأعمدة، والأسطر الخمسة التي تليه تعرض أول خمس عمليات حسب استهلاك الذاكرة. اكتب أسماء العمليات من عمود `COMMAND` كما تظهر على جهازك.

### Question 3
**Question:** Count the processes on your system with `ps aux | wc -l`. Subtract 1 for the header line and write the number.

**الحل:**
```bash
ps aux | wc -l
```
اطرح `1` من العدد الناتج لأن السطر الأول يحتوي على عناوين الأعمدة وليس عملية. ويمكن الحصول على العدد مباشرةً دون سطر العناوين باستعمال:
```bash
ps aux | tail -n +2 | wc -l
```

### Question 4
**Question:** Start `top` and copy the numbers from its `Tasks` line: total, running, sleeping, stopped, and zombie.

**الحل:**
```bash
top
```
اقرأ سطر `Tasks` في أعلى الشاشة وسجّل الأعداد كما تظهر عندك. للخروج اضغط `q`. هذه الأعداد تتغير من جهاز إلى آخر ومن لحظة إلى أخرى.

### Question 5
**Question:** Start `htop`, press `F5` for the tree view, and write the chain of parents from `systemd` down to your `htop`.

**الحل:**
```bash
htop
```
اضغط `F5` لعرض الشجرة. اتبع المسار الذي يظهر على جهازك من `systemd` إلى `htop` واكتب أسماء العمليات بالترتيب. لا توجد سلسلة واحدة ثابتة لكل الأجهزة، لأنها تعتمد على طريقة تشغيل الطرفية والبرنامج.

للخروج اضغط `F10` أو `q`.

### Question 6
**Question:** Start `sleep 120` in the background three times. Show the list of jobs, kill only job number 2, then show the list again.

**الحل:**
```bash
sleep 120 &
sleep 120 &
sleep 120 &
jobs
kill %2
jobs
```
الأمر `kill %2` ينهي المهمة رقم 2 فقط. إذا لم تكن أرقام المهام عندك مطابقة، استعمل الرقم الذي يظهر في `jobs`.

### Question 7
**Question:** Start `sleep 200` in the foreground, suspend it, resume it in the background, and stop it.

**الحل:**
```bash
sleep 200
```
اضغط `Ctrl+Z` لإيقافه مؤقتًا، ثم نفّذ:
```bash
bg
jobs
kill %1
```
إذا كان رقم المهمة مختلفًا، استعمل رقمها الفعلي الظاهر في `jobs`.

### Question 8
**Question:** Write a script named `procinfo.sh` that takes a process name as an argument. If the process is running, it prints `NAME is running (PID: first_pid_found)`; otherwise it prints `NAME is not running`. With no argument, it prints a usage message. Make it executable and run it with bash.

**الحل:**

أنشئ الملف:
```bash
nano procinfo.sh
```

ضع داخله:
```bash
#!/bin/bash

if [ "$#" -eq 0 ]; then
    echo "Usage: $0 PROCESS_NAME"
    exit 1
fi

name="$1"
pid=$(pgrep -x "$name" | head -n 1)

if [ -n "$pid" ]; then
    echo "$name is running (PID: $pid)"
else
    echo "$name is not running"
fi
```

احفظ الملف، ثم اجعله قابلًا للتنفيذ:
```bash
chmod +x procinfo.sh
```

التجربة:
```bash
./procinfo.sh sleep
./procinfo.sh process_does_not_exist
```
الأول يبحث عن عملية اسمها `sleep`، والثاني يختبر اسمًا غير موجود. تتغير النتيجة وPID حسب العمليات التي تعمل على جهازك.

### Question 9
**Question:** Run `df -h /` and write the percentage used. Run `du -sh ~` and write the size of your home folder.

**الحل:**
```bash
df -h /
du -sh ~
```
- في نتيجة `df -h /`، اقرأ قيمة العمود `Use%`؛ هذه هي نسبة استعمال القسم الذي يوجد عليه `/`.
- في نتيجة `du -sh ~`، اقرأ الحجم الذي يظهر؛ إنه الحجم الإجمالي للمجلد المنزلي.

لا يمكن تحديد النسبة والحجم دون تشغيل الأمرين على جهازك.

### Question 10
**Question:** Create a folder `homework3` with 3 text files. Archive it as `homework3.tar.gz`, list the archive, delete the folder, extract the archive, and prove with `ls` that the files are back.

**الحل:**
```bash
mkdir homework3

echo "File one" > homework3/file1.txt
echo "File two" > homework3/file2.txt
echo "File three" > homework3/file3.txt

tar -czf homework3.tar.gz homework3
tar -tzf homework3.tar.gz

rm -r homework3

tar -xzf homework3.tar.gz
ls homework3
```
بعد الأمر الأخير يجب أن تظهر الملفات الثلاثة:
`file1.txt` و`file2.txt` و`file3.txt`.

### Question 11
**Question:** What is a zombie process? Why can you not remove it by killing it?

**الحل:**
عملية الزومبي هي عملية انتهى تنفيذها، لكن العملية الأب لم تقرأ بعد حالة خروجها. لا يمكن إنهاؤها بإشارة قتل عادية لأنها انتهت بالفعل ولا تنفّذ أي تعليمات؛ الذي بقي هو سجلّها في جدول العمليات. تُزال عندما تستعمل العملية الأب `wait()` لقراءة حالة خروجها. وإذا انتهت العملية الأب، يتولى النظام تبنّي العملية وإعادة جمع حالتها.

### Question 12
**Question:** Explain the difference between `Ctrl+C` and `Ctrl+Z`, and between `bg` and `fg`.

**الحل:**
- `Ctrl+C`: يرسل `SIGINT` ويطلب إنهاء العملية التي تعمل في الواجهة.
- `Ctrl+Z`: يرسل `SIGTSTP` ويوقف العملية مؤقتًا.
- `bg`: يواصل تشغيل مهمة متوقفة في الخلفية.
- `fg`: يعيد المهمة إلى الواجهة لتعمل أمام المستخدم.

### Question 13
**Question:** Describe the lifecycle of a process using the words `fork`, `running`, `sleeping`, and `terminated`.

**الحل:**
تبدأ العملية الجديدة عندما تستعمل عملية موجودة `fork` لإنشاء عملية ابن. بعد إنشائها تصبح العملية جاهزة للتنفيذ، ثم يمكن أن تدخل حالة `running` عندما تحصل على المعالج. وإذا انتظرت حدثًا أو موردًا تدخل حالة `sleeping`. وعندما تنتهي من عملها تصل إلى حالة `terminated`. وقد يبقى سجلها مؤقتًا كعملية زومبي إلى أن تقرأ العملية الأب حالة خروجها.

---

## ملخص سريع للمصطلحات

| المصطلح | المعنى بالعربية |
|---|---|
| Process | عملية |
| PID | رقم العملية |
| PPID | رقم العملية الأب |
| Parent process | العملية الأب |
| Child process | العملية الابن |
| Running (R) | قيد التشغيل |
| Sleeping (S) | نائمة / تنتظر |
| Stopped (T) | متوقفة مؤقتًا |
| Zombie (Z) | عملية انتهت ولم تُجمع حالة خروجها بعد |
| Foreground | الواجهة |
| Background | الخلفية |
| Job | مهمة |
| Pipe (`|`) | تمرير ناتج أمر إلى أمر آخر |
| Redirect (`>`) | توجيه الناتج إلى ملف مع استبدال محتواه |
| Append (`>>`) | إضافة الناتج إلى نهاية الملف |
| Exit status (`$?`) | رمز خروج الأمر السابق |
| Argument (`$1`) | الوسيط الأول للسكربت |
| Archive | أرشيف |
| Shell | مفسّر الأوامر |

**تنبيه للتسليم:** أرقام PID، وأسماء العمليات، وأعداد `top`، ونسبة القرص، وحجم المجلد المنزلي، وسلسلة الآباء في `htop` هي نتائج خاصة بجهازك. شغّل الأوامر واكتب النتائج الفعلية بدل وضع أرقام افتراضية.
