# my-timetable
# -*- coding: utf-8 -*-
"""
英语家教工作台  （Python 桌面版）
运行方式：Python 3.x，直接运行本文件（无需安装第三方库）
功能：学生档案 / 个性化教学 / 作业管理 / 家长消息生成 / 数据备份
"""
import tkinter as tk
from tkinter import ttk, messagebox, filedialog
import json
import os
import time
from datetime import datetime

DATA_FILE = "家教数据.json"
LEVELS = ["初级", "中级", "高级", "备考KET", "备考PET", "其他"]
GRADES = ["小学四年级", "小学五年级", "小学六年级", "初一", "初二", "初三", "高一", "高二", "高三", "其他"]
STATUS = ["todo", "doing", "done"]
STATUS_TEXT = {"todo": "待完成", "doing": "进行中", "done": "已完成"}

# 家长消息模板：{家长} {姓名} 为自动占位符，其余由表单填写
TEMPLATES = {
    "课后反馈": {
        "icon": "📚",
        "fields": [("date", "上课日期", "date"), ("content", "本节学习内容", "text"),
                   ("performance", "课堂表现", "text"), ("homework", "作业要求", "text"),
                   ("due", "作业截止日期", "date")],
        "build": lambda v: "{家长}您好！\n\n今天是" + v['date'] + "的英语课，我们主要学习了「" + v['content'] +
                           "」。{姓名}本节课" + v['performance'] + "。\n\n📝 课后作业：" + v['homework'] +
                           "\n⏰ 请于 " + v['due'] + " 前完成。\n\n学习上有任何问题，欢迎随时与我联系。\n—— 英语老师"
    },
    "作业提醒": {
        "icon": "⏰",
        "fields": [("homework", "作业内容", "text"), ("due", "截止日期", "date"),
                   ("note", "补充说明", "text")],
        "build": lambda v: "{家长}您好！\n\n提醒一下{姓名}的英语作业：\n\n📝 " + v['homework'] +
                           "\n⏰ 截止日期：" + v['due'] + "\n\n" + v['note'] + "\n\n谢谢配合！\n—— 英语老师"
    },
    "学习进度汇报": {
        "icon": "📈",
        "fields": [("period", "汇报周期", "text"), ("progress", "当前学习进度", "text"),
                   ("improve", "进步表现", "text"), ("weak", "待加强部分", "text"),
                   ("advice", "家庭配合建议", "text")],
        "build": lambda v: "{家长}您好！\n\n向您汇报{姓名}的英语学习情况（" + v['period'] + "）：\n\n📊 学习进度：" +
                           v['progress'] + "\n🌟 进步表现：" + v['improve'] + "\n🎯 待加强：" + v['weak'] +
                           "\n\n💡 建议：" + v['advice'] + "\n\n我们会继续配合，帮助孩子稳步提升！\n—— 英语老师"
    },
    "调课通知": {
        "icon": "📅",
        "fields": [("reason", "原因", "text"), ("old", "原上课时间", "text"),
                   ("new", "调整后时间", "text")],
        "build": lambda v: "{家长}您好！\n\n因" + v['reason'] + "，{姓名}的英语课需要调整：\n\n原时间：" +
                           v['old'] + "\n调整为：" + v['new'] +
                           "\n\n给您带来不便，敬请谅解。如有疑问请随时联系我。\n—— 英语老师"
    },
    "表扬鼓励": {
        "icon": "🌟",
        "fields": [("matter", "表扬事项", "text"), ("detail", "具体表现", "text")],
        "build": lambda v: "{家长}您好！\n\n想和您分享一个好消息：{姓名}最近在「" + v['matter'] +
                           "」方面表现非常出色！\n\n" + v['detail'] +
                           "\n\n学习态度也更积极了，继续保持一定会有更大进步。加油！\n—— 英语老师"
    }
}


def today():
    return datetime.now().strftime("%Y-%m-%d")


def default_data():
    return {"students": [], "homework": [], "messages": [], "lessons": []}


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


def by_id(data, sid):
    for s in data["students"]:
        if s["id"] == sid:
            return s
    return None


class StudentDialog(tk.Toplevel):
    def __init__(self, parent, student=None):
        tk.Toplevel.__init__(self, parent)
        self.title("编辑学生档案" if student else "新增学生档案")
        self.geometry("480x560")
        self.resizable(False, False)
        self.transient(parent)
        self.result = None

        f = ttk.Frame(self, padding=16)
        f.pack(fill="both", expand=True)

        ttk.Label(f, text="基本信息", font=("Microsoft YaHei", 10, "bold"), foreground="#2563eb").pack(anchor="w")
        self.e = {}
        fields = [
            ("name", "姓名 *", "text"), ("grade", "年级", "grade"),
            ("school", "学校", "text"), ("level", "英语水平", "level"),
            ("phone", "学生电话", "text"), ("wechat", "微信", "text"),
            ("parentName", "家长称呼", "text"), ("parentPhone", "家长电话", "text")
        ]
        for key, label, typ in fields:
            row = ttk.Frame(f)
            row.pack(fill="x", pady=3)
            ttk.Label(row, text=label, width=12).pack(side="left")
            if typ == "grade":
                w = ttk.Combobox(row, values=GRADES, width=30)
            elif typ == "level":
                w = ttk.Combobox(row, values=LEVELS, width=30)
            else:
                w = ttk.Entry(row, width=32)
            w.pack(side="left", fill="x", expand=True)
            self.e[key] = w

        ttk.Label(f, text="个性化教学", font=("Microsoft YaHei", 10, "bold"),
                  foreground="#2563eb").pack(anchor="w", pady=(14, 4))
        for key, label in [("goals", "学习目标"), ("weakness", "薄弱环节"), ("notes", "教学备注")]:
            ttk.Label(f, text=label).pack(anchor="w")
            txt = tk.Text(f, height=3, width=48)
            txt.pack(fill="x", pady=(2, 6))
            self.e[key] = txt

        btns = ttk.Frame(f)
        btns.pack(fill="x", pady=12)
        ttk.Button(btns, text="取消", command=self.destroy).pack(side="right", padx=5)
        ttk.Button(btns, text="保存", command=self.ok).pack(side="right")

        if student:
            for key, w in self.e.items():
                val = student.get(key, "")
                if isinstance(w, tk.Text):
                    w.insert("1.0", val)
                else:
                    w.set(val) if hasattr(w, "set") else w.insert(0, val)
        self.e["name"].focus()

    def ok(self):
        name = self.e["name"].get().strip()
        if not name:
            messagebox.showwarning("提示", "请填写学生姓名", parent=self)
            return
        self.result = {}
        for key, w in self.e.items():
            if isinstance(w, tk.Text):
                self.result[key] = w.get("1.0", "end").strip()
            else:
                self.result[key] = w.get().strip()
        self.result["name"] = name
        self.destroy()


class HomeworkDialog(tk.Toplevel):
    def __init__(self, parent, students, homework=None):
        tk.Toplevel.__init__(self, parent)
        self.title("编辑作业" if homework else "布置新作业")
        self.geometry("460x460")
        self.resizable(False, False)
        self.transient(parent)
        self.result = None

        f = ttk.Frame(self, padding=16)
        f.pack(fill="both", expand=True)

        ttk.Label(f, text="学生 *").pack(anchor="w")
        self.c_stu = ttk.Combobox(f, values=[s["name"] for s in students], state="readonly")
        self.c_stu.pack(fill="x", pady=(3, 10))

        ttk.Label(f, text="作业标题 *").pack(anchor="w")
        self.e_title = ttk.Entry(f)
        self.e_title.pack(fill="x", pady=(3, 10))

        ttk.Label(f, text="作业要求 / 内容").pack(anchor="w")
        self.t_req = tk.Text(f, height=5, width=48)
        self.t_req.pack(fill="x", pady=(3, 10))

        row = ttk.Frame(f)
        row.pack(fill="x")
        ttk.Label(row, text="完成状态").pack(side="left")
        self.c_status = ttk.Combobox(row, values=[STATUS_TEXT[s] for s in STATUS], state="readonly", width=10)
        self.c_status.pack(side="left", padx=6)
        ttk.Label(row, text="布置日期").pack(side="left", padx=(12, 0))
        self.e_assign = ttk.Entry(row, width=12)
        self.e_assign.pack(side="left", padx=4)
        ttk.Label(row, text="截止日期").pack(side="left", padx=(8, 0))
        self.e_due = ttk.Entry(row, width=12)
        self.e_due.pack(side="left", padx=4)

        ttk.Label(f, text="完成反馈（选填）").pack(anchor="w", pady=(12, 0))
        self.e_feedback = ttk.Entry(f)
        self.e_feedback.pack(fill="x", pady=3)

        btns = ttk.Frame(f)
        btns.pack(fill="x", pady=16)
        ttk.Button(btns, text="取消", command=self.destroy).pack(side="right", padx=5)
        ttk.Button(btns, text="保存", command=self.ok).pack(side="right")

        if students:
            self.c_stu.current(0)
        self.e_assign.insert(0, today())
        self.c_status.current(0)
        if homework:
            idx = next((i for i, s in enumerate(students) if s["id"] == homework["studentId"]), 0)
            self.c_stu.current(idx)
            self.e_title.insert(0, homework["title"])
            self.t_req.insert("1.0", homework.get("requirement", ""))
            self.c_status.current(STATUS.index(homework.get("status", "todo")))
            self.e_assign.delete(0, "end")
            self.e_assign.insert(0, homework.get("assignDate", today()))
            self.e_due.insert(0, homework.get("due", ""))
            self.e_feedback.insert(0, homework.get("feedback", ""))
        self.e_title.focus()

    def ok(self):
        title = self.e_title.get().strip()
        if not title:
            messagebox.showwarning("提示", "请填写作业标题", parent=self)
            return
        self.result = {
            "title": title,
            "requirement": self.t_req.get("1.0", "end").strip(),
            "status": STATUS[self.c_status.current()],
            "assignDate": self.e_assign.get().strip(),
            "due": self.e_due.get().strip(),
            "feedback": self.e_feedback.get().strip()
        }
        self.destroy()


class LessonDialog(tk.Toplevel):
    def __init__(self, parent):
        tk.Toplevel.__init__(self, parent)
        self.title("添加课堂记录")
        self.geometry("460x420")
        self.resizable(False, False)
        self.transient(parent)
        self.result = None

        f = ttk.Frame(self, padding=16)
        f.pack(fill="both", expand=True)
        ttk.Label(f, text="上课日期").pack(anchor="w")
        self.e_date = ttk.Entry(f)
        self.e_date.insert(0, today())
        self.e_date.pack(fill="x", pady=(3, 10))
        ttk.Label(f, text="课时时长").pack(anchor="w")
        self.e_dur = ttk.Entry(f)
        self.e_dur.pack(fill="x", pady=(3, 10))
        ttk.Label(f, text="教学内容").pack(anchor="w")
        self.t_content = tk.Text(f, height=4, width=48)
        self.t_content.pack(fill="x", pady=(3, 10))
        ttk.Label(f, text="课堂表现").pack(anchor="w")
        self.t_perf = tk.Text(f, height=4, width=48)
        self.t_perf.pack(fill="x", pady=(3, 10))
        btns = ttk.Frame(f)
        btns.pack(fill="x", pady=12)
        ttk.Button(btns, text="取消", command=self.destroy).pack(side="right", padx=5)
        ttk.Button(btns, text="保存", command=self.ok).pack(side="right")

    def ok(self):
        self.result = {
            "date": self.e_date.get().strip(),
            "duration": self.e_dur.get().strip(),
            "content": self.t_content.get("1.0", "end").strip(),
            "performance": self.t_perf.get("1.0", "end").strip()
        }
        self.destroy()


class App:
    def __init__(self, root):
        self.root = root
        root.title("英语家教工作台")
        root.geometry("940x660")
        self.data = load_data()
        self.generated = ""
        self.build_ui()
        self.refresh_all()

    def build_ui(self):
        top = tk.Frame(self.root, bg="#2563eb", height=56)
        top.pack(fill="x")
        top.pack_propagate(False)
        tk.Label(top, text="🎓 英语家教工作台", bg="#2563eb", fg="white",
                 font=("Microsoft YaHei", 16, "bold")).pack(side="left", padx=18)
        self.lbl_stat = tk.Label(top, text="", bg="#2563eb", fg="#dbeafe",
                                 font=("Microsoft YaHei", 10))
        self.lbl_stat.pack(side="right", padx=18)

        bar = ttk.Frame(self.root, padding=8)
        bar.pack(fill="x")
        ttk.Button(bar, text="💾 备份数据", command=self.export_data).pack(side="left", padx=3)
        ttk.Button(bar, text="📂 恢复数据", command=self.import_data).pack(side="left", padx=3)
        ttk.Button(bar, text="🗑 清空数据", command=self.clear_all).pack(side="left", padx=3)

        nb = ttk.Notebook(self.root)
        nb.pack(fill="both", expand=True, padx=10, pady=(0, 10))

        # --- 学生档案 ---
        f1 = ttk.Frame(nb)
        nb.add(f1, text="👥 学生档案")
        ctrl = ttk.Frame(f1, padding=8)
        ctrl.pack(fill="x")
        ttk.Button(ctrl, text="＋ 新增学生", command=self.add_student).pack(side="left")
        ttk.Button(ctrl, text="✏️ 编辑", command=self.edit_student).pack(side="left", padx=5)
        ttk.Button(ctrl, text="📖 课堂记录", command=self.add_lesson).pack(side="left", padx=5)
        ttk.Button(ctrl, text="🗑 删除", command=self.del_student).pack(side="left", padx=5)
        cols = ("name", "grade", "school", "level", "parent", "phone")
        self.tree_stu = ttk.Treeview(f1, columns=cols, show="headings", height=18)
        for c, t, w in zip(cols, ["姓名", "年级", "学校", "英语水平", "家长称呼", "家长电话"], [90, 100, 140, 100, 100, 120]):
            self.tree_stu.heading(c, text=t)
            self.tree_stu.column(c, width=w)
        self.tree_stu.pack(fill="both", expand=True, padx=8, pady=(0, 8))
        ttk.Label(f1, text="双击学生可查看完整档案与个性化教学信息",
                  font=("Microsoft YaHei", 8), foreground="#94a3b8").pack(pady=(0, 6))
        self.tree_stu.bind("<Double-1>", lambda e: self.view_student())

        # --- 作业管理 ---
        f2 = ttk.Frame(nb)
        nb.add(f2, text="📝 作业管理")
        ctrl2 = ttk.Frame(f2, padding=8)
        ctrl2.pack(fill="x")
        ttk.Button(ctrl2, text="＋ 布置作业", command=self.add_homework).pack(side="left")
        ttk.Button(ctrl2, text="✏️ 编辑", command=self.edit_homework).pack(side="left", padx=5)
        ttk.Button(ctrl2, text="🔄 切换状态", command=self.cycle_homework).pack(side="left", padx=5)
        ttk.Button(ctrl2, text="🗑 删除", command=self.del_homework).pack(side="left", padx=5)
        hcols = ("stu", "title", "status", "assign", "due", "feedback")
        self.tree_hw = ttk.Treeview(f2, columns=hcols, show="headings", height=18)
        for c, t, w in zip(hcols, ["学生", "作业标题", "状态", "布置日期", "截止日期", "反馈"], [80, 180, 80, 100, 100, 160]):
            self.tree_hw.heading(c, text=t)
            self.tree_hw.column(c, width=w)
        self.tree_hw.pack(fill="both", expand=True, padx=8, pady=(0, 8))

        # --- 家长沟通 ---
        f3 = ttk.Frame(nb)
        nb.add(f3, text="💬 家长沟通")
        left = ttk.Frame(f3, padding=10)
        left.pack(side="left", fill="both", expand=True)
        ttk.Label(left, text="选择学生", font=("Microsoft YaHei", 9, "bold")).pack(anchor="w")
        self.c_msg_stu = ttk.Combobox(left, values=[], state="readonly")
        self.c_msg_stu.pack(fill="x", pady=(3, 10))
        ttk.Label(left, text="选择模板", font=("Microsoft YaHei", 9, "bold")).pack(anchor="w")
        self.c_tpl = ttk.Combobox(left, values=list(TEMPLATES.keys()), state="readonly")
        self.c_tpl.pack(fill="x", pady=(3, 8))
        if TEMPLATES:
            self.c_tpl.current(0)
        self.c_tpl.bind("<<ComboboxSelected>>", lambda e: self.build_msg_fields())
        self.fields_frame = ttk.Frame(left)
        self.fields_frame.pack(fill="x")
        ttk.Button(left, text="✨ 生成消息", command=self.generate_message).pack(fill="x", pady=10)

        right = ttk.Frame(f3, padding=10)
        right.pack(side="right", fill="both", expand=True)
        ttk.Label(right, text="消息预览", font=("Microsoft YaHei", 9, "bold")).pack(anchor="w")
        self.txt_msg = tk.Text(right, height=14, wrap="word", font=("Microsoft YaHei", 10))
        self.txt_msg.pack(fill="both", expand=True, pady=3)
        btns = ttk.Frame(right)
        btns.pack(fill="x", pady=6)
        ttk.Button(btns, text="📋 复制消息", command=self.copy_message).pack(side="left", padx=3)
        ttk.Button(btns, text="💾 保存记录", command=self.save_message).pack(side="left", padx=3)

        # --- 沟通记录 ---
        f4 = ttk.Frame(nb)
        nb.add(f4, text="🕐 沟通记录")
        ttk.Button(f4, text="🗑 删除选中记录", command=self.del_message).pack(anchor="w", padx=8, pady=6)
        mcol = ("date", "student", "tpl", "content")
        self.tree_msg = ttk.Treeview(f4, columns=mcol, show="headings", height=18)
        for c, t, w in zip(mcol, ["时间", "学生", "模板", "消息内容"], [140, 80, 100, 520]):
            self.tree_msg.heading(c, text=t)
            self.tree_msg.column(c, width=w)
        self.tree_msg.pack(fill="both", expand=True, padx=8, pady=(0, 8))

        self.build_msg_fields()

    def refresh_all(self):
        # 统计
        self.lbl_stat.config(text="学生 %d 人 · 作业 %d 项 · 沟通 %d 条" %
                             (len(self.data["students"]), len(self.data["homework"]), len(self.data["messages"])))
        # 学生表
        for row in self.tree_stu.get_children():
            self.tree_stu.delete(row)
        for s in self.data["students"]:
            self.tree_stu.insert("", "end", iid=s["id"], values=(
                s.get("name", ""), s.get("grade", ""), s.get("school", ""),
                s.get("level", ""), s.get("parentName", ""), s.get("parentPhone", "")))
        # 作业表
        for row in self.tree_hw.get_children():
            self.tree_hw.delete(row)
        for h in self.data["homework"]:
            s = by_id(self.data, h["studentId"])
            self.tree_hw.insert("", "end", iid=h["id"], values=(
                s["name"] if s else "未知", h.get("title", ""),
                STATUS_TEXT.get(h.get("status", "todo"), "待完成"),
                h.get("assignDate", ""), h.get("due", ""), h.get("feedback", "")))
        # 沟通记录
        for row in self.tree_msg.get_children():
            self.tree_msg.delete(row)
        for m in reversed(self.data["messages"]):
            s = by_id(self.data, m["studentId"])
            self.tree_msg.insert("", "end", iid=m["id"], values=(
                m.get("date", ""), s["name"] if s else "未知",
                m.get("tplName", ""), m.get("content", "")))
        # 下拉框
        names = [s["name"] for s in self.data["students"]]
        self.c_msg_stu["values"] = names
        if names:
            self.c_msg_stu.current(0)

    def selected_student(self):
        sel = self.tree_stu.selection()
        if not sel:
            return None
        return by_id(self.data, sel[0])

    def add_student(self):
        dlg = StudentDialog(self.root)
        self.root.wait_window(dlg)
        if dlg.result:
            dlg.result["id"] = "s" + str(int(time.time() * 1000))
            self.data["students"].append(dlg.result)
            save_data(self.data)
            self.refresh_all()
            messagebox.showinfo("完成", "学生已添加")

    def edit_student(self):
        s = self.selected_student()
        if not s:
            messagebox.showwarning("提示", "请先选中一名学生")
            return
        dlg = StudentDialog(self.root, s)
        self.root.wait_window(dlg)
        if dlg.result:
            dlg.result["id"] = s["id"]
            self.data["students"] = [dlg.result if x["id"] == s["id"] else x for x in self.data["students"]]
            save_data(self.data)
            self.refresh_all()

    def view_student(self):
        s = self.selected_student()
        if not s:
            return
        lessons = [l for l in self.data["lessons"] if l["studentId"] == s["id"]]
        hw = [h for h in self.data["homework"] if h["studentId"] == s["id"]]
        info = "【%s】\n\n年级：%s\n学校：%s\n水平：%s\n家长：%s %s\n\n🎯 学习目标：\n%s\n\n⚠️ 薄弱环节：\n%s\n\n📌 教学备注：\n%s\n\n📖 课堂记录 %d 次\n📝 作业 %d 项" % (
            s.get("name", ""), s.get("grade", ""), s.get("school", ""),
            s.get("level", ""), s.get("parentName", ""), s.get("parentPhone", ""),
            s.get("goals", "未填写"), s.get("weakness", "未填写"), s.get("notes", "未填写"),
            len(lessons), len(hw))
        if lessons:
            info += "\n\n最近课堂：\n"
            for l in lessons[-3:]:
                info += "· %s %s %s\n" % (l.get("date", ""), l.get("duration", ""), l.get("content", "")[:40])
        messagebox.showinfo("学生档案", info)

    def del_student(self):
        s = self.selected_student()
        if not s:
            messagebox.showwarning("提示", "请先选中一名学生")
            return
        if messagebox.askyesno("确认", "确定删除学生「%s」？相关作业与记录也会一并删除。" % s["name"]):
            self.data["students"] = [x for x in self.data["students"] if x["id"] != s["id"]]
            self.data["homework"] = [x for x in self.data["homework"] if x["studentId"] != s["id"]]
            self.data["lessons"] = [x for x in self.data["lessons"] if x["studentId"] != s["id"]]
            save_data(self.data)
            self.refresh_all()

    def add_lesson(self):
        s = self.selected_student()
        if not s:
            messagebox.showwarning("提示", "请先选中一名学生")
            return
        dlg = LessonDialog(self.root)
        self.root.wait_window(dlg)
        if dlg.result:
            dlg.result["id"] = "l" + str(int(time.time() * 1000))
            dlg.result["studentId"] = s["id"]
            self.data["lessons"].append(dlg.result)
            save_data(self.data)
            messagebox.showinfo("完成", "课堂记录已保存")

    def add_homework(self):
        if not self.data["students"]:
            messagebox.showwarning("提示", "请先添加学生")
            return
        dlg = HomeworkDialog(self.root, self.data["students"])
        self.root.wait_window(dlg)
        if dlg.result:
            dlg.result["id"] = "h" + str(int(time.time() * 1000))
            dlg.result["studentId"] = self.data["students"][self.c_msg_stu.current() if self.c_msg_stu.current() >= 0 else 0]["id"]
            self.data["homework"].append(dlg.result)
            save_data(self.data)
            self.refresh_all()

    def edit_homework(self):
        sel = self.tree_hw.selection()
        if not sel:
            messagebox.showwarning("提示", "请先选中一项作业")
            return
        h = next((x for x in self.data["homework"] if x["id"] == sel[0]), None)
        if not h:
            return
        dlg = HomeworkDialog(self.root, self.data["students"], h)
        self.root.wait_window(dlg)
        if dlg.result:
            dlg.result["id"] = h["id"]
            dlg.result["studentId"] = h["studentId"]
            self.data["homework"] = [dlg.result if x["id"] == h["id"] else x for x in self.data["homework"]]
            save_data(self.data)
            self.refresh_all()

    def cycle_homework(self):
        sel = self.tree_hw.selection()
        if not sel:
            messagebox.showwarning("提示", "请先选中一项作业")
            return
        for h in self.data["homework"]:
            if h["id"] == sel[0]:
                h["status"] = STATUS[(STATUS.index(h.get("status", "todo")) + 1) % 3]
        save_data(self.data)
        self.refresh_all()

    def del_homework(self):
        sel = self.tree_hw.selection()
        if not sel:
            messagebox.showwarning("提示", "请先选中一项作业")
            return
        if messagebox.askyesno("确认", "确定删除这条作业？"):
            self.data["homework"] = [x for x in self.data["homework"] if x["id"] != sel[0]]
            save_data(self.data)
            self.refresh_all()

    def build_msg_fields(self):
        for w in self.fields_frame.winfo_children():
            w.destroy()
        self.msg_vars = {}
        tpl_name = self.c_tpl.get()
        if tpl_name not in TEMPLATES:
            return
        for key, label, typ in TEMPLATES[tpl_name]["fields"]:
            row = ttk.Frame(self.fields_frame)
            row.pack(fill="x", pady=3)
            ttk.Label(row, text=label, width=14).pack(side="left")
            var = tk.StringVar(value=today() if typ == "date" else "")
            e = ttk.Entry(row, textvariable=var, width=28)
            e.pack(side="left", fill="x", expand=True)
            self.msg_vars[key] = var

    def generate_message(self):
        idx = self.c_msg_stu.current()
        if idx < 0 or idx >= len(self.data["students"]):
            messagebox.showwarning("提示", "请先选择学生")
            return
        s = self.data["students"][idx]
        tpl_name = self.c_tpl.get()
        if tpl_name not in TEMPLATES:
            return
        v = {k: var.get().strip() for k, var in self.msg_vars.items()}
        parent = s.get("parentName") or (s.get("name", "") + "家长")
        text = TEMPLATES[tpl_name]["build"](v)
        text = text.replace("{家长}", parent).replace("{姓名}", s.get("name", ""))
        self.generated = text
        self.txt_msg.delete("1.0", "end")
        self.txt_msg.insert("1.0", text)
        self._tpl_name = tpl_name
        self._stu_id = s["id"]

    def copy_message(self):
        if not self.generated:
            messagebox.showwarning("提示", "请先生成消息")
            return
        self.root.clipboard_clear()
        self.root.clipboard_append(self.generated)
        messagebox.showinfo("完成", "消息已复制到剪贴板，可直接粘贴到微信发送")

    def save_message(self):
        if not self.generated:
            messagebox.showwarning("提示", "请先生成消息")
            return
        self.data["messages"].append({
            "id": "m" + str(int(time.time() * 1000)),
            "studentId": self._stu_id,
            "date": datetime.now().strftime("%Y-%m-%d %H:%M"),
            "tplName": self._tpl_name,
            "content": self.generated
        })
        save_data(self.data)
        self.refresh_all()
        messagebox.showinfo("完成", "沟通记录已保存")

    def del_message(self):
        sel = self.tree_msg.selection()
        if not sel:
            messagebox.showwarning("提示", "请先选中一条记录")
            return
        if messagebox.askyesno("确认", "确定删除这条沟通记录？"):
            self.data["messages"] = [x for x in self.data["messages"] if x["id"] != sel[0]]
            save_data(self.data)
            self.refresh_all()

    def export_data(self):
        path = filedialog.asksaveasfilename(defaultextension=".json",
                                            filetypes=[("JSON 文件", "*.json")],
                                            initialfile="家教数据备份.json")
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
                if "students" not in d:
                    raise ValueError("bad format")
                self.data = d
                save_data(self.data)
                self.refresh_all()
                messagebox.showinfo("完成", "导入成功，共 %d 名学生" % len(d["students"]))
            except Exception:
                messagebox.showerror("错误", "文件格式不正确")

    def clear_all(self):
        if messagebox.askyesno("警告", "确定清空全部数据？此操作不可恢复，建议先备份！"):
            self.data = default_data()
            save_data(self.data)
            self.refresh_all()
            messagebox.showinfo("完成", "数据已清空")


if __name__ == "__main__":
    root = tk.Tk()
    app = App(root)
    root.mainloop()
