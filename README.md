# shopping-lens
Shopping Lens was created to reduce the stress of mental calculations during shopping. Many people feel pressured or uncomfortable at checkout counters. Our tool instantly calculates totals, removes confusion, and gives users control over spending. More than a university project, it’s a practical, confidence-boosting solution for everyday life.
<br>
Author-Abdul Raffay
import tkinter as tk
from tkinter import ttk, messagebox
import pyodbc
import sqlite3
import json   #ds
import os     #fc
import math
import hashlib
from datetime import datetime

# -------------------- DATABASE CONFIG --------------------
DB_PATH = r"C:\Users\User\Documents\shoping lens database.accdb"
CONN_STR = fr"Driver={{Microsoft Access Driver (*.mdb, *.accdb)}};DBQ={DB_PATH};"


def connect_db():
    return pyodbc.connect(CONN_STR)


# -------------------- CRUD FUNCTIONS --------------------
def insert_record(name, price, qty, discount, total, category, tax):
    try:
        conn = connect_db()
        cur = conn.cursor()
        query = """
        INSERT INTO [shopping lens]
        (product_name, price, quantity, discount, total, category, tax)
        VALUES (?, ?, ?, ?, ?, ?, ?)
        """
        cur.execute(query, (name, float(price), int(qty), float(discount), float(total), category, float(tax)))
        conn.commit()
        conn.close()
        return True
    except Exception as e:
        messagebox.showerror("Insert Error", f"Failed to insert:\n{e}")
        return False


def update_record(rec_id, name, price, qty, discount, total, category, tax):
    try:
        conn = connect_db()
        cur = conn.cursor()
        query = """
        UPDATE [shopping lens]
        SET product_name=?, price=?, quantity=?, discount=?, total=?, category=?, tax=?
        WHERE ID=?
        """
        cur.execute(query,
                    (name, float(price), int(qty), float(discount), float(total), category, float(tax), int(rec_id)))
        conn.commit()
        conn.close()
        return True
    except Exception as e:
        messagebox.showerror("Update Error", f"Failed to update:\n{e}")
        return False


def delete_record(rec_id):
    try:
        conn = connect_db()
        cur = conn.cursor()
        cur.execute("DELETE FROM [shopping lens] WHERE ID=?", (int(rec_id),))
        conn.commit()
        conn.close()
        return True
    except Exception as e:
        messagebox.showerror("Delete Error", f"Failed to delete:\n{e}")
        return False


def delete_all_records():
    """Delete all records from the database"""
    try:
        conn = connect_db()
        cur = conn.cursor()
        cur.execute("DELETE FROM [shopping lens]")
        conn.commit()
        conn.close()
        return True
    except Exception as e:
        messagebox.showerror("Delete All Error", f"Failed to delete all records:\n{e}")
        return False


def fetch_all():
    try:
        conn = connect_db()
        cur = conn.cursor()
        cur.execute("SELECT * FROM [shopping lens] ORDER BY ID ASC")  # Changed to ASC for proper ID order
        rows = cur.fetchall()
        conn.close()
        return rows
    except Exception as e:
        messagebox.showerror("Error", f"Cannot fetch data:\n{e}")
        return []


# -------------------- USER DATABASE --------------------
def init_user_db():
    conn = sqlite3.connect("users.db")
    cur = conn.cursor()
    cur.execute("""
        CREATE TABLE IF NOT EXISTS users (
            id INTEGER PRIMARY KEY AUTOINCREMENT,
            username TEXT UNIQUE NOT NULL,
            password TEXT NOT NULL
        )
    """)
    conn.commit()
    conn.close()


def add_user(username, password):
    try:
        conn = sqlite3.connect("users.db")
        cur = conn.cursor()
        cur.execute("INSERT INTO users (username, password) VALUES (?, ?)", (username, password))
        conn.commit()
        conn.close()
        return True
    except sqlite3.IntegrityError:
        return False


def validate_user(username, password):
    conn = sqlite3.connect("users.db")
    cur = conn.cursor()
    cur.execute("SELECT * FROM users WHERE username=? AND password=?", (username, password))
    user = cur.fetchone()
    conn.close()
    return user


# ------------------ Purple Opening Screen ------------------
class OpeningScreen:
    def __init__(self, root):
        self.root = root
        self.root.title("Shopping Lens")
        self.root.state('zoomed')
        self.root.resizable(True, True)
        self.root.configure(bg="#000000")

        screen_width = self.root.winfo_screenwidth()
        screen_height = self.root.winfo_screenheight()

        self.canvas = tk.Canvas(self.root, width=screen_width, height=screen_height, highlightthickness=0)
        self.canvas.pack(fill="both", expand=True)
        self._draw_purple_gradient(screen_width, screen_height)

        self.title_alpha = 0.0
        self.subtitle_alpha = 0.0
        self.emoji_scale = 0.4
        self.progress_value = 0

        center_x = screen_width // 2
        title_y = screen_height // 3
        subtitle_y = title_y + 50
        progress_y = subtitle_y + 80
        button_y = progress_y + 60

        self.emoji = tk.Label(self.canvas, text="🛒💰", font=("Arial", 44), bg="#1a1a2e", fg="#f2f2ff")
        self.title = tk.Label(self.canvas, text="Shopping Lens", font=("Helvetica", 34, "bold"),
                              bg="#1a1a2e", fg="#f2f2ff")
        self.subtitle = tk.Label(self.canvas, text="Smart Budget & Sale Calculator - PKR", font=("Segoe UI", 14),
                                 bg="#1a1a2e", fg="#dcdcff")

        self.emoji_window = self.canvas.create_window(center_x, title_y - 60, window=self.emoji)
        self.title_window = self.canvas.create_window(center_x, title_y, window=self.title)
        self.subtitle_window = self.canvas.create_window(center_x, subtitle_y, window=self.subtitle)

        self.progress = ttk.Progressbar(self.canvas, length=360, mode='determinate')
        self.progress_window = self.canvas.create_window(center_x, progress_y, window=self.progress)

        self.start_btn = tk.Button(self.canvas, text="🚀 Start Shopping",
                                   font=("Segoe UI", 13, "bold"),
                                   bg="#6c6cff", fg="white",
                                   padx=26, pady=10, relief="flat", cursor="hand2",
                                   command=self.open_main_app)
        self.start_btn_window = None

        self.canvas.after(250, self._animate_title)

    def _draw_purple_gradient(self, width, height):
        top = (26, 10, 44)
        bot = (70, 24, 110)
        for i in range(height):
            r = int(top[0] + (bot[0] - top[0]) * (i / height))
            g = int(top[1] + (bot[1] - top[1]) * (i / height))
            b = int(top[2] + (bot[2] - top[2]) * (i / height))
            color = f'#{r:02x}{g:02x}{b:02x}'
            self.canvas.create_line(0, i, width, i, fill=color)

    def _animate_title(self):
        if self.emoji_scale < 1.0:
            self.emoji_scale += 0.04
            size = max(20, int(44 * self.emoji_scale))
            self.emoji.config(font=("Arial", size))

        if self.title_alpha < 1.0:
            self.title_alpha += 0.06
            if self.title_alpha >= 1.0:
                self.title.config(fg="#f2f2ff")
            else:
                colors = ["#333333", "#666666", "#999999", "#cccccc", "#f2f2ff"]
                idx = min(int(self.title_alpha * len(colors)), len(colors) - 1)
                self.title.config(fg=colors[idx])
            self.canvas.after(30, self._animate_title)
        else:
            self.canvas.after(140, self._animate_subtitle)

    def _animate_subtitle(self):
        if self.subtitle_alpha < 1.0:
            self.subtitle_alpha += 0.06
            if self.subtitle_alpha >= 1.0:
                self.subtitle.config(fg="#dcdcff")
            else:
                colors = ["#333333", "#666666", "#999999", "#cccccc", "#dcdcff"]
                idx = min(int(self.subtitle_alpha * len(colors)), len(colors) - 1)
                self.subtitle.config(fg=colors[idx])
            self.canvas.after(30, self._animate_subtitle)
        else:
            self.canvas.after(200, self._start_loading)

    def _start_loading(self):
        self._animate_progress()
        self._pulse_emoji()

    def _animate_progress(self):
        if self.progress_value < 100:
            self.progress_value += 2
            self.progress['value'] = self.progress_value
            self.canvas.after(20, self._animate_progress)
        else:
            self.canvas.after(300, self._show_start)

    def _pulse_emoji(self):
        def pulse():
            current = getattr(self, "_pulse_phase", 0)
            size = int(44 * (0.95 + 0.05 * math.sin(current)))
            self.emoji.config(font=("Arial", size))
            self._pulse_phase = current + 0.2
            if self.progress_value < 100:
                self.canvas.after(80, pulse)
            else:
                self.emoji.config(font=("Arial", 44))

        self._pulse_phase = 0
        pulse()

    def _show_start(self):
        if self.start_btn_window is None:
            center_x = self.root.winfo_screenwidth() // 2
            progress_y = self.root.winfo_screenheight() // 2 + 20
            button_y = progress_y + 60
            self.start_btn_window = self.canvas.create_window(center_x, button_y, window=self.start_btn)
            self.start_btn.bind("<Enter>", lambda e: self.start_btn.config(bg="#8a8aff"))
            self.start_btn.bind("<Leave>", lambda e: self.start_btn.config(bg="#6c6cff"))
            self._bounce_step = 0
            self._bounce_in()
        else:
            pass

    def _bounce_in(self):
        if getattr(self, "_bounce_step", 0) < 12:
            step = getattr(self, "_bounce_step", 0)
            offset = int(-12 + (12 - step))
            center_x = self.root.winfo_screenwidth() // 2
            progress_y = self.root.winfo_screenheight() // 2 + 20
            button_y = progress_y + 60
            self.canvas.coords(self.start_btn_window, center_x, button_y + offset)
            self._bounce_step = step + 1
            self.canvas.after(18, self._bounce_in)
        else:
            center_x = self.root.winfo_screenwidth() // 2
            progress_y = self.root.winfo_screenheight() // 2 + 20
            button_y = progress_y + 60
            self.canvas.coords(self.start_btn_window, center_x, button_y - 12)

    def open_main_app(self):
        self.root.destroy()
        main_root = tk.Tk()
        app = LoginScreen(main_root)
        main_root.mainloop()


# ------------------ Login Screen ------------------
class LoginScreen:
    def __init__(self, root):
        self.root = root
        self.root.title("Shopping Lens - Login")
        self.root.state('zoomed')
        self.root.configure(bg="#1a1a2e")
        self.root.resizable(True, True)

        self.create_login_ui()
        self.load_users()

    def create_login_ui(self):
        main_frame = tk.Frame(self.root, bg="#1a1a2e")
        main_frame.place(relx=0.5, rely=0.5, anchor="center")

        title_label = tk.Label(main_frame, text="🛒💰 Shopping Lens",
                               font=("Helvetica", 24, "bold"),
                               bg="#1a1a2e", fg="#f2f2ff")
        title_label.pack(pady=(0, 30))

        subtitle_label = tk.Label(main_frame, text="Login to Your Account",
                                  font=("Segoe UI", 12),
                                  bg="#1a1a2e", fg="#dcdcff")
        subtitle_label.pack(pady=(0, 40))

        form_frame = tk.Frame(main_frame, bg="#1a1a2e")
        form_frame.pack(fill="x", pady=20)

        tk.Label(form_frame, text="Username:", bg="#1a1a2e", fg="#dcdcff",
                 font=("Segoe UI", 11)).grid(row=0, column=0, sticky='w', pady=8)
        self.username_entry = tk.Entry(form_frame, width=25, font=("Segoe UI", 11))
        self.username_entry.grid(row=0, column=1, padx=10, pady=8)

        tk.Label(form_frame, text="Password:", bg="#1a1a2e", fg="#dcdcff",
                 font=("Segoe UI", 11)).grid(row=1, column=0, sticky='w', pady=8)
        self.password_entry = tk.Entry(form_frame, width=25, show="*", font=("Segoe UI", 11))
        self.password_entry.grid(row=1, column=1, padx=10, pady=8)

        btn_frame = tk.Frame(main_frame, bg="#1a1a2e")
        btn_frame.pack(pady=30)

        login_btn = tk.Button(btn_frame, text="🔐 Login",
                              font=("Segoe UI", 12, "bold"),
                              bg="#6c6cff", fg="white",
                              padx=20, pady=8, relief="flat", cursor="hand2",
                              command=self.login)
        login_btn.pack(pady=5)

        signup_btn = tk.Button(btn_frame, text="👤 Create Account",
                               font=("Segoe UI", 10),
                               bg="#4a4a8c", fg="white",
                               padx=15, pady=5, relief="flat", cursor="hand2",
                               command=self.show_signup)
        signup_btn.pack(pady=5)

        guest_btn = tk.Button(btn_frame, text="👻 Continue as Guest",
                              font=("Segoe UI", 9),
                              bg="#2a2a4a", fg="#dcdcff",
                              padx=10, pady=4, relief="flat", cursor="hand2",
                              command=self.guest_login)
        guest_btn.pack(pady=10)

        self.root.bind('<Return>', lambda e: self.login())

    def show_signup(self):
        signup_window = tk.Toplevel(self.root)
        signup_window.title("Create Account")
        signup_window.state('zoomed')
        signup_window.configure(bg="#1a1a2e")
        signup_window.resizable(True, True)
        signup_window.transient(self.root)
        signup_window.grab_set()

        main_frame = tk.Frame(signup_window, bg="#1a1a2e")
        main_frame.place(relx=0.5, rely=0.5, anchor="center")

        tk.Label(main_frame, text="👤 Create New Account",
                 font=("Helvetica", 20, "bold"),
                 bg="#1a1a2e", fg="#f2f2ff").pack(pady=(0, 30))

        form_frame = tk.Frame(main_frame, bg="#1a1a2e")
        form_frame.pack(fill="x", pady=20)

        tk.Label(form_frame, text="Username:", bg="#1a1a2e", fg="#dcdcff", font=("Segoe UI", 11)).grid(row=0, column=0,
                                                                                                       sticky='w',
                                                                                                       pady=8)
        signup_username = tk.Entry(form_frame, width=25, font=("Segoe UI", 11))
        signup_username.grid(row=0, column=1, padx=10, pady=8)

        tk.Label(form_frame, text="Password:", bg="#1a1a2e", fg="#dcdcff", font=("Segoe UI", 11)).grid(row=1, column=0,
                                                                                                       sticky='w',
                                                                                                       pady=8)
        signup_password = tk.Entry(form_frame, width=25, show="*", font=("Segoe UI", 11))
        signup_password.grid(row=1, column=1, padx=10, pady=8)

        tk.Label(form_frame, text="Confirm Password:", bg="#1a1a2e", fg="#dcdcff", font=("Segoe UI", 11)).grid(row=2,
                                                                                                               column=0,
                                                                                                               sticky='w',
                                                                                                               pady=8)
        confirm_password = tk.Entry(form_frame, width=25, show="*", font=("Segoe UI", 11))
        confirm_password.grid(row=2, column=1, padx=10, pady=8)

        def create_account():
            username = signup_username.get().strip()
            password = signup_password.get()
            confirm = confirm_password.get()

            if not username or not password:
                messagebox.showerror("Error", "Please fill all fields!")
                return

            if password != confirm:
                messagebox.showerror("Error", "Passwords don't match!")
                return

            if username in self.users:
                messagebox.showerror("Error", "Username already exists!")
                return

            self.users[username] = {
                'password': self.hash_password(password),
                'created_at': datetime.now().isoformat()
            }
            self.save_users()
            messagebox.showinfo("Success", "Account created successfully!")
            signup_window.destroy()

        tk.Button(main_frame, text="Create Account",
                  font=("Segoe UI", 11, "bold"),
                  bg="#6c6cff", fg="white",
                  padx=20, pady=8, relief="flat", cursor="hand2",
                  command=create_account).pack(pady=20)

    def hash_password(self, password):
        return hashlib.sha256(password.encode()).hexdigest()

    def load_users(self):
        try:
            if os.path.exists('users.json'):
                with open('users.json', 'r') as f:
                    self.users = json.load(f)
            else:
                self.users = {}
        except:
            self.users = {}

    def save_users(self):
        try:
            with open('users.json', 'w') as f:
                json.dump(self.users, f, indent=2)
        except:
            pass

    def login(self):
        username = self.username_entry.get().strip()
        password = self.password_entry.get()

        if not username or not password:
            messagebox.showerror("Error", "Please enter username and password!")
            return

        if username in self.users:
            if self.users[username]['password'] == self.hash_password(password):
                self.open_main_app(username)
            else:
                messagebox.showerror("Error", "Invalid password!")
        else:
            messagebox.showerror("Error", "User not found!")

    def guest_login(self):
        self.open_main_app("Guest")

    def open_main_app(self, username):
        self.root.destroy()
        main_root = tk.Tk()
        app = ShoppingLens(main_root, username)
        main_root.mainloop()


# ------------------ Main App ------------------
class ShoppingLens:
    def __init__(self, root, username):
        self.root = root
        self.username = username
        self.root.title(f"Shopping Lens 🛒💰 - PKR ({username})")
        self.root.state('zoomed')

        self.colors = {
            'bg': '#121212', 'card': '#1a1a1a', 'card_inner': '#2a2a2a',
            'text': '#dcdcdc', 'muted': '#a8a8a8', 'accent': '#BB86FC',
            'success': '#03DAC6', 'warning': '#CF6679', 'sale': '#FF6B6B'
        }

        self.items = []
        self._last_removed = []
        self.item_map = {}
        self.budget = 0.0
        self.categories = ["Clothing", "Electronics", "Food", "Books", "Other"]
        self.total_discount_saved = 0.0
        self.selected_id = None

        self.create_ui()
        self.load_data()
        self.update_stats()

    def create_ui(self):
        self.root.configure(bg=self.colors['bg'])

        main_container = tk.Frame(self.root, bg=self.colors['bg'])
        main_container.pack(fill='both', expand=True, padx=10, pady=5)

        top_section = tk.Frame(main_container, bg=self.colors['bg'])
        top_section.pack(fill='both', expand=True, pady=5)

        # Header with user info and budget
        header = tk.Frame(top_section, bg=self.colors['card'])
        header.pack(fill='x', pady=5)

        tk.Label(header, text=f"🛒💰 Shopping Lens - {self.username}", font=("Arial", 18, "bold"),
                 bg=self.colors['card'], fg=self.colors['accent']).pack(side='left', padx=10)

        budget_frame = tk.Frame(header, bg=self.colors['card'])
        budget_frame.pack(side='right', padx=10)
        tk.Label(budget_frame, text="Budget (PKR):", bg=self.colors['card'], fg=self.colors['text']).pack(side='left')
        self.budget_var = tk.StringVar(value=str(self.budget))
        budget_entry = tk.Entry(budget_frame, textvariable=self.budget_var, width=12)
        budget_entry.pack(side='left', padx=5)
        tk.Button(budget_frame, text="Set", command=self.set_budget).pack(side='left')

        self.budget_status = tk.Label(header, text="Budget not set", bg=self.colors['card'], fg=self.colors['text'])
        self.budget_status.pack(side='right', padx=20)

        # Input section - TAX FIELD ADDED NEXT TO DISCOUNT
        input_card = tk.Frame(top_section, bg=self.colors['card'], relief='raised', bd=1)
        input_card.pack(fill='x', pady=5)

        fields_frame = tk.Frame(input_card, bg=self.colors['card'])
        fields_frame.pack(padx=10, pady=10)

        # Row 1
        tk.Label(fields_frame, text="Item Name:", bg=self.colors['card'], fg=self.colors['text']).grid(row=0, column=0,
                                                                                                       sticky='w',
                                                                                                       pady=2)
        self.item_name = tk.Entry(fields_frame, width=20)
        self.item_name.grid(row=0, column=1, padx=5, pady=2)

        tk.Label(fields_frame, text="Price (PKR):", bg=self.colors['card'], fg=self.colors['text']).grid(row=0,
                                                                                                         column=2,
                                                                                                         sticky='w',
                                                                                                         pady=2)
        self.item_price = tk.Entry(fields_frame, width=10)
        self.item_price.grid(row=0, column=3, padx=5, pady=2)

        tk.Label(fields_frame, text="Quantity:", bg=self.colors['card'], fg=self.colors['text']).grid(row=0, column=4,
                                                                                                      sticky='w',
                                                                                                      pady=2)
        self.item_qty = tk.Entry(fields_frame, width=8)
        self.item_qty.grid(row=0, column=5, padx=5, pady=2)

        # Row 2 - TAX ADDED HERE NEXT TO DISCOUNT
        tk.Label(fields_frame, text="Category:", bg=self.colors['card'], fg=self.colors['text']).grid(row=1, column=0,
                                                                                                      sticky='w',
                                                                                                      pady=2)
        self.category_var = tk.StringVar(value="Other")
        category_menu = ttk.Combobox(fields_frame, textvariable=self.category_var,
                                     values=self.categories, width=12)
        category_menu.grid(row=1, column=1, padx=5, pady=2)

        tk.Label(fields_frame, text="Discount %:", bg=self.colors['card'], fg=self.colors['text']).grid(row=1, column=2,
                                                                                                        sticky='w',
                                                                                                        pady=2)
        self.discount_var = tk.StringVar(value="0")
        discount_entry = tk.Entry(fields_frame, textvariable=self.discount_var, width=8)
        discount_entry.grid(row=1, column=3, padx=5, pady=2)

        # TAX FIELD ADDED HERE
        tk.Label(fields_frame, text="Tax %:", bg=self.colors['card'], fg=self.colors['text']).grid(row=1, column=4,
                                                                                                   sticky='w', pady=2)
        self.tax_var = tk.StringVar(value="0")
        tax_entry = tk.Entry(fields_frame, textvariable=self.tax_var, width=8)
        tax_entry.grid(row=1, column=5, padx=5, pady=2)

        tk.Label(fields_frame, text="Total (PKR):", bg=self.colors['card'], fg=self.colors['text']).grid(row=1,
                                                                                                         column=6,
                                                                                                         sticky='w',
                                                                                                         pady=2)
        self.total_var = tk.StringVar()
        total_entry = tk.Entry(fields_frame, textvariable=self.total_var, width=12, state='readonly')
        total_entry.grid(row=1, column=7, padx=5, pady=2)

        # Buttons
        btn_frame = tk.Frame(input_card, bg=self.colors['card'])
        btn_frame.pack(pady=5)

        tk.Button(btn_frame, text="➕ Add Item", command=self.add_item,
                  bg=self.colors['accent'], fg='white').pack(side='left', padx=2)
        tk.Button(btn_frame, text="✏️ Update Item", command=self.update_selected_item).pack(side='left', padx=2)
        tk.Button(btn_frame, text="🗑️ Remove Item", command=self.remove_selected).pack(side='left', padx=2)
        tk.Button(btn_frame, text="↶ Undo Remove", command=self.undo_remove).pack(side='left', padx=2)
        tk.Button(btn_frame, text="💾 Save Session", command=self.save_session).pack(side='left', padx=2)
        tk.Button(btn_frame, text="🗑️ Clear All", command=self.clear_all).pack(side='left', padx=2)
        tk.Button(btn_frame, text="Calculate Total", command=self.calculate_total).pack(side='left', padx=2)

        # Table Section
        table_frame = tk.Frame(top_section, bg=self.colors['bg'])
        table_frame.pack(expand=True, fill='both', pady=5)

        # Table with correct columns including TAX
        self.tree = ttk.Treeview(table_frame,
                                 columns=("ID", "Name", "Price", "Qty", "Discount", "Tax", "Total", "Category"),
                                 show='headings', height=15)

        columns = {
            "ID": 60,
            "Name": 200,
            "Price": 100,
            "Qty": 70,
            "Discount": 80,
            "Tax": 80,
            "Total": 120,
            "Category": 100
        }

        for col, width in columns.items():
            self.tree.heading(col, text=col)
            self.tree.column(col, width=width, minwidth=width)

        scrollbar = ttk.Scrollbar(table_frame, orient="vertical", command=self.tree.yview)
        self.tree.configure(yscrollcommand=scrollbar.set)
        self.tree.pack(side='left', fill='both', expand=True)
        scrollbar.pack(side='right', fill='y')

        self.tree.bind("<<TreeviewSelect>>", self.on_select)

        # Statistics
        stats_card = tk.Frame(self.root, bg=self.colors['card'], relief='raised', bd=1)
        stats_card.pack(fill='x', padx=10, pady=5)

        self.stats_label = tk.Label(stats_card, text="Total: Rs 0.00 | Items: 0 | Remaining: Rs 0.00",
                                    font=("Arial", 11, "bold"),
                                    bg=self.colors['card'], fg=self.colors['success'])
        self.stats_label.pack(pady=8)

        # FIXED: Changed Enter key binding to avoid conflicts
        self.item_name.bind('<Return>', lambda e: self.add_item())
        self.root.bind('<Delete>', lambda e: self.remove_selected())
        self.root.after(100, lambda: self.item_name.focus())

    def calculate_total(self):
        try:
            price = float(self.item_price.get() or 0)
            qty = int(self.item_qty.get() or 0)
            discount = float(self.discount_var.get() or 0)
            tax = float(self.tax_var.get() or 0)

            # Calculate total with discount and tax
            subtotal = price * qty
            discount_amount = subtotal * (discount / 100)
            tax_amount = subtotal * (tax / 100)
            total = subtotal - discount_amount + tax_amount

            # FIXED DECIMAL ISSUE - Simple display without extra decimals
            self.total_var.set(f"{total:.0f}" if total == int(total) else f"{total:.2f}")

        except ValueError:
            messagebox.showerror("Input Error", "Please enter valid numbers!")

    def add_item(self):
        try:
            name = self.item_name.get().strip()
            price_str = self.item_price.get().strip()
            qty_str = self.item_qty.get().strip()
            discount_str = self.discount_var.get().strip()
            tax_str = self.tax_var.get().strip()

            if not name:
                messagebox.showerror("Error", "Please enter item name!")
                self.item_name.focus()
                return

            if not price_str:
                messagebox.showerror("Error", "Please enter price!")
                self.item_price.focus()
                return

            if not qty_str:
                messagebox.showerror("Error", "Please enter quantity!")
                self.item_qty.focus()
                return

            price = float(price_str)
            qty = int(qty_str)
            discount = float(discount_str or 0)
            tax = float(tax_str or 0)
            category = self.category_var.get()

            if price <= 0 or qty <= 0:
                messagebox.showerror("Error", "Price and Quantity must be greater than 0!")
                return

            # Calculate total
            self.calculate_total()
            total = float(self.total_var.get() or 0)

            # Insert into database
            if insert_record(name, price, qty, discount, total, category, tax):
                messagebox.showinfo("Success", "Product added successfully!")
                self.load_data()
                self.clear_form()
                self.check_budget()

        except ValueError:
            messagebox.showerror("Input Error", "Please enter valid numbers!")

    def update_selected_item(self):
        if not self.selected_id:
            messagebox.showwarning("Select", "Please select an item to update!")
            return

        try:
            name = self.item_name.get().strip()
            price_str = self.item_price.get().strip()
            qty_str = self.item_qty.get().strip()
            discount_str = self.discount_var.get().strip()
            tax_str = self.tax_var.get().strip()
            category = self.category_var.get()

            if not name or not price_str or not qty_str:
                messagebox.showerror("Error", "Please fill all required fields!")
                return

            price = float(price_str)
            qty = int(qty_str)
            discount = float(discount_str or 0)
            tax = float(tax_str or 0)

            if price <= 0 or qty <= 0:
                messagebox.showerror("Error", "Price and Quantity must be greater than 0!")
                return

            # Calculate total
            self.calculate_total()
            total = float(self.total_var.get() or 0)

            # Update in database
            if update_record(self.selected_id, name, price, qty, discount, total, category, tax):
                messagebox.showinfo("Success", "Product updated successfully!")
                self.load_data()
                self.clear_form()
                self.check_budget()

        except ValueError:
            messagebox.showerror("Input Error", "Please enter valid numbers!")

    def remove_selected(self):
        if not self.selected_id:
            messagebox.showwarning("Select", "Please select an item to delete!")
            return

        if messagebox.askyesno("Confirm Delete", "Are you sure you want to delete this item?"):
            if delete_record(self.selected_id):
                messagebox.showinfo("Success", "Item deleted successfully!")
                self.load_data()
                self.clear_form()
                self.check_budget()

    def load_data(self):
        for row in self.tree.get_children():
            self.tree.delete(row)

        rows = fetch_all()
        for row in rows:
            # FIXED: Convert Decimal to float to avoid type errors
            price_val = float(row[2]) if hasattr(row[2], 'as_tuple') else float(row[2])
            total_val = float(row[5]) if hasattr(row[5], 'as_tuple') else float(row[5])
            tax_val = float(row[7]) if hasattr(row[7], 'as_tuple') else float(row[7])

            display_values = (
                row[0],  # ID
                row[1],  # Name
                f"Rs {price_val:.0f}" if price_val == int(price_val) else f"Rs {price_val:.2f}",  # Price
                row[3],  # Quantity
                f"{row[4]}%",  # Discount
                f"{tax_val}%",  # Tax
                f"Rs {total_val:.0f}" if total_val == int(total_val) else f"Rs {total_val:.2f}",  # Total
                row[6]  # Category
            )
            self.tree.insert("", "end", values=display_values)

        self.update_stats()

    def on_select(self, event):
        selected = self.tree.selection()
        if selected:
            try:
                item = self.tree.item(selected[0])
                values = item['values']
                if values:
                    self.selected_id = values[0]
                    self.item_name.delete(0, 'end')
                    self.item_name.insert(0, values[1])

                    # Extract numeric value from price string
                    price_str = values[2].replace('Rs', '').strip()
                    self.item_price.delete(0, 'end')
                    self.item_price.insert(0, price_str)

                    self.item_qty.delete(0, 'end')
                    self.item_qty.insert(0, values[3])

                    # Extract numeric value from discount
                    discount_str = values[4].replace('%', '').strip()
                    self.discount_var.set(discount_str)

                    # Extract numeric value from tax
                    tax_str = values[5].replace('%', '').strip()
                    self.tax_var.set(tax_str)

                    self.category_var.set(values[7])

                    # Calculate and set total
                    self.calculate_total()

            except Exception as e:
                print(f"Selection error: {e}")

    def clear_form(self):
        self.selected_id = None
        self.item_name.delete(0, 'end')
        self.item_price.delete(0, 'end')
        self.item_qty.delete(0, 'end')
        self.discount_var.set("0")
        self.tax_var.set("0")
        self.total_var.set("")
        self.category_var.set("Other")
        # Set focus back to item name after clearing
        self.item_name.focus()

    def set_budget(self):
        try:
            budget = float(self.budget_var.get() or 0)
            if budget < 0:
                messagebox.showerror("Input Error", "Budget cannot be negative!")
                return

            self.budget = budget
            self.budget_status.config(text=f"Budget: Rs {budget:.0f}", foreground="green")
            messagebox.showinfo("Success", f"Budget set to Rs {budget:.0f}")
            self.check_budget()
        except ValueError:
            messagebox.showerror("Input Error", "Please enter a valid budget amount!")

    def check_budget(self):
        try:
            if self.budget == 0:
                return

            rows = fetch_all()
            # FIXED: Convert Decimal to float to avoid type errors
            total_expense = sum([float(row[5]) if hasattr(row[5], 'as_tuple') else float(row[5]) for row in rows])

            if total_expense > self.budget:
                self.budget_status.config(text=f"Over Budget! Total: Rs {total_expense:.0f}", foreground="red")
            else:
                remaining = self.budget - total_expense
                self.budget_status.config(text=f"Within Budget. Remaining: Rs {remaining:.0f}", foreground="green")

        except Exception as e:
            print(f"Budget check error: {e}")

    def update_stats(self):
        rows = fetch_all()
        # FIXED: Convert Decimal to float to avoid type errors
        total_spent = sum([float(row[5]) if hasattr(row[5], 'as_tuple') else float(row[5]) for row in rows])
        item_count = len(rows)
        remaining = float(self.budget) - total_spent  # Ensure both are float

        # FIXED DECIMAL DISPLAY IN STATS
        stats_text = f"Total: Rs {total_spent:.0f} | Items: {item_count} | Remaining: Rs {remaining:.0f}"

        if remaining < 0:
            color = self.colors['warning']
        else:
            color = self.colors['success']

        self.stats_label.config(text=stats_text, fg=color)

    def save_session(self):
        data = {
            'budget': self.budget,
            'timestamp': datetime.now().isoformat()
        }
        try:
            with open(f'shopping_session_{self.username}.json', 'w') as f:
                json.dump(data, f, indent=2)
            messagebox.showinfo("Success", "Session saved successfully!")
        except Exception as e:
            messagebox.showerror("Error", f"Failed to save session: {str(e)}")

    def undo_remove(self):
        messagebox.showinfo("Info", "Undo feature would require additional implementation")

    def clear_all(self):
        if messagebox.askyesno("Confirm",
                               "Are you sure you want to delete ALL data from database?\nThis action cannot be undone!"):
            if delete_all_records():
                messagebox.showinfo("Success", "All data cleared successfully!")
                self.load_data()
                self.clear_form()
                self.check_budget()
            else:
                messagebox.showerror("Error", "Failed to clear all data!")


# -------------------- START --------------------
if __name__ == "__main__":
    init_user_db()
    login_root = tk.Tk()
    login_app = LoginScreen(login_root)
    login_root.mainloop()
