[Uploading 课表.py…]()
# -*- coding: utf-8 -*-
"""
我的课表 · 上课提醒  （Python 桌面版）
运行方式：Python 3.x，直接运行本文件（无需安装第三方库）
功能：周课表 / 下一节倒计时 / 上课提醒 / 课程增删改 / 数据备份
"""
import tkinter as tk
from tkinter import ttk, messagebox, filedialog
import json
import os
import time
from datetime import datetime, timedelta

DATA_FILE = "课表数据.json"
DAYS = ["周一", "周二", "周三", "周四", "周五", "周六", "周日"]
# 节次: (节次, 开始, 结束)
PERIODS = [
    (1, "08:10", "08:55"), (2, "09:00", "09:45"),
    (3, "10:15", "11:00"), (4, "11:05", "11:50"),
    (5, "14:30", "15:15"), (6, "15:20", "16:05"),
    (7, "16:25", "17:10"), (8, "17:15", "18:00"),
    (9, "19:10", "19:55"), (10, "20:00", "20:45"),
    (11, "20:50", "21:35")
]
COLORS = ["#dcfce7", "#dbeafe", "#fce7f3", "#ffedd5", "#fef3c7", "#ede9fe", "#cffafe", "#e2e8f0"]
DOT_COLORS = ["#22c55e", "#3b82f6", "#ec4899", "#f97316", "#f59e0b", "#8b5cf6", "#06b6d4", "#64748b"]

DEFAULT_COURSES = [
    ("形势与政策(3)", 1, 1, 2, "E2A402", 6),
    ("人工智能概论", 1, 3, 4, "E2A404", 0),
    ("PSP", 1, 5, 6, "E1A503", 2),
    ("BCPC N", 1, 7, 8, "GA201", 6),
    ("PSP", 2, 1, 2, "8602", 2),
    ("大学物理学III(2)", 2, 3, 4, "E1A107", 3),
    ("FCS", 2, 7, 8, "6B110", 4),
    ("大学体育(3)", 3, 3, 4, "TW06", 1),
    ("PSP", 4, 1, 2, "8505", 2),
    ("大学物理学III(2)", 4, 5, 6, "E1A107", 3),
    ("BCPC N", 4, 7, 7, "E1A310", 6),
    ("ASC", 4, 8, 8, "E1A403", 5),
    ("FCS", 5, 3, 4, "8401", 4)
]


def default_data():
    courses = []
    for i, (name, day, start, end, loc, color) in enumerate(DEFAULT_COURSES):
        courses.append({
            "id": "c%d" % i, "name": name, "day": day,
            "start": start, "end": end, "loc": loc, "color": color
        })
    return {"courses": courses, "before": 10, "remind": False}


def load_data():
    if os.path.exists(DATA_FILE):
        try:
            with open(DATA_FILE, "r", encoding="utf-8") as f:
                return json.load(f)
        except Exception:
            pass
    return default_data()


def save_data(data):
    try:
        with open(DATA_FILE, "w", encoding="utf-8") as f:
            json.dump(data, f, ensure_ascii=False, indent=2)
    except Exception as e:
        messagebox.showerror("保存失败", str(e))


def to_minutes(t):
    h, m = t.split(":")
    return int(h) * 60 + int(m)


def next_occurrence(course, now):
    """计算课程下一次开始时间"""
    diff = course["day"] - now.isoweekday()
    if diff < 0:
        diff += 7
    day = datetime(now.year, now.month, now.day) + timedelta(days=diff)
    t = to_minutes(PERIODS[course["start"] - 1][1])
    dt = day.replace(hour=t // 60, minute=t % 60)
    if dt <= now:
        dt += timedelta(days=7)
    return dt


class CourseDialog(tk.Toplevel):
    """添加/编辑课程弹窗"""

    def __init__(self, parent, course=None):
        tk.Toplevel.__init__(self, parent)
        self.title("编辑课程" if course else "添加课程")
        self.geometry("380x420")
        self.resizable(False, False)
        self.transient(parent)
        self.result = None

        f = ttk.Frame(self, padding=16)
        f.pack(fill="both", expand=True)

        ttk.Label(f, text="课程名称 *").pack(anchor="w")
        self.e_name = ttk.Entry(f)
        self.e_name.pack(fill="x", pady=(3, 10))

        ttk.Label(f, text="教室 / 地点").pack(anchor="w")
        self.e_loc = ttk.Entry(f)
        self.e_loc.pack(fill="x", pady=(3, 10))

        row = ttk.Frame(f)
        row.pack(fill="x", pady=4)
        ttk.Label(row, text="星期").pack(side="left")
        self.c_day = ttk.Combobox(row, values=DAYS, state="readonly", width=8)
        self.c_day.pack(side="left", padx=6)
        ttk.Label(row, text="开始节").pack(side="left", padx=(10, 0))
        self.c_start = ttk.Combobox(row, values=[str(i) for i in range(1, 12)], state="readonly", width=5)
        self.c_start.pack(side="left", padx=6)
        ttk.Label(row, text="结束节").pack(side="left", padx=(10, 0))
        self.c_end = ttk.Combobox(row, values=[str(i) for i in range(1, 12)], state="readonly", width=5)
        self.c_end.pack(side="left", padx=6)

        ttk.Label(f, text="标识颜色").pack(anchor="w", pady=(14, 4))
        self.color_frame = ttk.Frame(f)
        self.color_frame.pack(anchor="w")
        self.chosen_color = 0
        self.color_labels = []
        for i, c in enumerate(DOT_COLORS):
            lbl = tk.Label(self.color_frame, bg=c, width=2, height=1, cursor="hand2", relief="ridge")
            lbl.grid(row=0, column=i, padx=3)
            lbl.bind("<Button-1>", lambda e, idx=i: self.pick_color(idx))
            self.color_labels.append(lbl)

        btns = ttk.Frame(f)
        btns.pack(fill="x", pady=20)
        ttk.Button(btns, text="取消", command=self.destroy).pack(side="right", padx=5)
        ttk.Button(btns, text="保存", command=self.ok).pack(side="right")

        if course:
            self.e_name.insert(0, course["name"])
            self.e_loc.insert(0, course["loc"])
            self.c_day.current(course["day"] - 1)
            self.c_start.current(course["start"] - 1)
            self.c_end.current(course["end"] - 1)
            self.pick_color(course["color"])
        else:
            self.c_day.current(0)
            self.c_start.current(0)
            self.c_end.current(1)
            self.pick_color(0)
        self.pick_color(self.chosen_color)
        self.e_name.focus()

    def pick_color(self, idx):
        self.chosen_color = idx
        for i, lbl in enumerate(self.color_labels):
            lbl.config(relief="solid" if i == idx else "ridge", bd=3 if i == idx else 1)

    def ok(self):
        name = self.e_name.get().strip()
        if not name:
            messagebox.showwarning("提示", "请填写课程名称", parent=self)
            return
        s = int(self.c_start.get())
        e = int(self.c_end.get())
        if e < s:
            messagebox.showwarning("提示", "结束节次不能早于开始节次", parent=self)
            return
        self.result = {
            "name": name, "loc": self.e_loc.get().strip(),
            "day": self.c_day.current() + 1,
            "start": s, "end": e, "color": self.chosen_color
        }
        self.destroy()


class App:
    def __init__(self, root):
        self.root = root
        root.title("我的课表 · 上课提醒")
        root.geometry("980x660")
        self.data = load_data()
        self.cells = {}
        self.last_reminded = {}
        self.build_ui()
        self.tick()
        self.check_reminders()

    def build_ui(self):
        top = tk.Frame(self.root, bg="#4f46e5", height=104)
        top.pack(fill="x")
        top.pack_propagate(False)
        self.lbl_countdown = tk.Label(top, text="", bg="#4f46e5", fg="white",
                                      font=("Microsoft YaHei", 19, "bold"))
        self.lbl_countdown.pack(pady=(14, 2))
        self.lbl_sub = tk.Label(top, text="", bg="#4f46e5", fg="#e0e7ff",
                                font=("Microsoft YaHei", 10))
        self.lbl_sub.pack()

        bar = tk.Frame(self.root, pady=8)
        bar.pack(fill="x", padx=12)
        ttk.Button(bar, text="＋ 添加课程", command=self.add_course).pack(side="left", padx=3)
        ttk.Button(bar, text="🔔 提醒设置", command=self.remind_settings).pack(side="left", padx=3)
        ttk.Button(bar, text="💾 导出备份", command=self.export_data).pack(side="left", padx=3)
        ttk.Button(bar, text="📂 导入恢复", command=self.import_data).pack(side="left", padx=3)
        ttk.Button(bar, text="↺ 重置课表", command=self.reset_data).pack(side="left", padx=3)

        grid = tk.Frame(self.root)
        grid.pack(fill="both", expand=True, padx=12, pady=4)

        tk.Label(grid, text="节次", font=("Microsoft YaHei", 9, "bold")).grid(row=0, column=0)
        for d in range(7):
            tk.Label(grid, text=DAYS[d], font=("Microsoft YaHei", 10, "bold")).grid(row=0, column=d + 1)

        for p in range(11):
            tk.Label(grid, text="%d\n%s" % (p + 1, PERIODS[p][1]),
                     font=("Microsoft YaHei", 8), fg="#64748b").grid(row=p + 1, column=0, sticky="ns")
            for d in range(7):
                cell = tk.Label(grid, text="", bg="#f8fafc", relief="ridge", bd=1,
                                font=("Microsoft YaHei", 9), cursor="hand2",
                                wraplength=110, justify="center")
                cell.grid(row=p + 1, column=d + 1, sticky="nsew", padx=1, pady=1)
                cell.bind("<Button-1>", lambda e, dd=d + 1, pp=p + 1: self.on_cell_click(dd, pp))
                self.cells[(d + 1, p + 1)] = cell

        for i in range(8):
            grid.columnconfigure(i, weight=1)
        for i in range(12):
            grid.rowconfigure(i, weight=1)

        tk.Label(self.root, text="数据保存在本程序同目录的 JSON 文件 · 点击空白格添加课程，点击课程编辑",
                 font=("Microsoft YaHei", 8), fg="#94a3b8").pack(pady=4)
        self.refresh_grid()

    def refresh_grid(self):
        for cell in self.cells.values():
            cell.config(text="", bg="#f8fafc")
        for course in self.data["courses"]:
            for p in range(course["start"], course["end"] + 1):
                cell = self.cells.get((course["day"], p))
                if cell:
                    txt = course["name"]
                    if course["loc"]:
                        txt += "\n" + course["loc"]
                    cell.config(text=txt, bg=COLORS[course["color"] % len(COLORS)])

    def tick(self):
        now = datetime.now()
        items = []
        for c in self.data["courses"]:
            s = next_occurrence(c, now)
            mins = to_minutes(PERIODS[c["end"] - 1][2]) - to_minutes(PERIODS[c["start"] - 1][1])
            e = s + timedelta(minutes=mins)
            items.append((s, e, c))
        items.sort(key=lambda x: x[0])

        ongoing = None
        for it in items:
            if it[0] <= now < it[1]:
                ongoing = it
                break

        if ongoing:
            s, e, c = ongoing
            left = int((e - now).total_seconds())
            self.lbl_countdown.config(text="正在上课：%s" % c["name"])
            self.lbl_sub.config(text="%s · 剩余 %02d:%02d 下课" % (c["loc"], left // 60, left % 60))
        elif items:
            s, e, c = items[0]
            left = int((s - now).total_seconds())
            d = left // 86400
            h = left % 86400 // 3600
            m = left % 3600 // 60
            sec = left % 60
            t = ("%d天 " % d if d else "") + "%02d:%02d:%02d" % (h, m, sec)
            self.lbl_countdown.config(text="下一节：%s · 还有 %s" % (c["name"], t))
            self.lbl_sub.config(text="%s %s · 第%d节 · %s" % (
                DAYS[c["day"] - 1], PERIODS[c["start"] - 1][1], c["start"], c["loc"]))
        else:
            self.lbl_countdown.config(text="暂无课程")
            self.lbl_sub.config(text="点击「添加课程」开始排课")

        self.root.after(1000, self.tick)

    def check_reminders(self):
        if self.data.get("remind"):
            now = datetime.now()
            before = self.data.get("before", 10) * 60
            for c in self.data["courses"]:
                s = next_occurrence(c, now)
                delta = (s - now).total_seconds()
                key = c["id"] + s.strftime("%Y%m%d%H%M")
                if 0 < delta <= before and self.last_reminded.get(key) != True:
                    self.last_reminded[key] = True
                    messagebox.showinfo(
                        "上课提醒",
                        "%s 将在 %d 分钟后于 %s 开始（第%d节）" %
                        (c["name"], int(delta // 60), c["loc"], c["start"]))
        self.root.after(60000, self.check_reminders)

    def find_course(self, day, period):
        for c in self.data["courses"]:
            if c["day"] == day and c["start"] <= period <= c["end"]:
                return c
        return None

    def on_cell_click(self, day, period):
        course = self.find_course(day, period)
        dlg = CourseDialog(self.root, course)
        self.root.wait_window(dlg)
        if dlg.result:
            if course:
                dlg.result["id"] = course["id"]
                self.data["courses"] = [
                    dlg.result if x["id"] == course["id"] else x for x in self.data["courses"]
                ]
            else:
                dlg.result["id"] = "c" + str(int(time.time() * 1000))
                dlg.result["day"] = day
                self.data["courses"].append(dlg.result)
            save_data(self.data)
            self.refresh_grid()

    def add_course(self):
        dlg = CourseDialog(self.root)
        self.root.wait_window(dlg)
        if dlg.result:
            dlg.result["id"] = "c" + str(int(time.time() * 1000))
            self.data["courses"].append(dlg.result)
            save_data(self.data)
            self.refresh_grid()

    def remind_settings(self):
        from tkinter import simpledialog
        on = messagebox.askyesno("提醒设置",
                                 "是否开启上课提醒？\n（需保持本程序打开，关闭窗口后无法提醒）")
        self.data["remind"] = on
        if on:
            b = simpledialog.askinteger("提前提醒", "提前多少分钟提醒？",
                                        initialvalue=self.data.get("before", 10),
                                        minvalue=1, maxvalue=60, parent=self.root)
            if b:
                self.data["before"] = b
        save_data(self.data)
        messagebox.showinfo("完成", "上课提醒已%s" % ("开启" if on else "关闭"))

    def export_data(self):
        path = filedialog.asksaveasfilename(
            defaultextension=".json", filetypes=[("JSON 文件", "*.json")],
            initialfile="课表备份.json")
        if path:
            with open(path, "w", encoding="utf-8") as f:
                json.dump(self.data, f, ensure_ascii=False, indent=2)
            messagebox.showinfo("完成", "备份已导出到：\n" + path)

    def import_data(self):
        path = filedialog.askopenfilename(filetypes=[("JSON 文件", "*.json")])
        if path:
            try:
                with open(path, "r", encoding="utf-8") as f:
                    d = json.load(f)
                if "courses" not in d:
                    raise ValueError("bad format")
                self.data = d
                save_data(self.data)
                self.refresh_grid()
                messagebox.showinfo("完成", "导入成功，共 %d 节课" % len(d["courses"]))
            except Exception:
                messagebox.showerror("错误", "文件格式不正确")

    def reset_data(self):
        if messagebox.askyesno("确认", "恢复为初始课表？当前修改将被覆盖。"):
            self.data = default_data()
            save_data(self.data)
            self.refresh_grid()
            messagebox.showinfo("完成", "已恢复初始课表")


if __name__ == "__main__":
    root = tk.Tk()
    app = App(root)
    root.mainloop()
