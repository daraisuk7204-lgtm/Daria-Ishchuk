# Daria-Ishchuk
DATA_FILE = "movies.json"

def load_movies():
    if os.path.exists(DATA_FILE):
        with open(DATA_FILE, "r", encoding="utf-8") as f:
            return json.load(f)
    return []

def save_movies(movies):
    with open(DATA_FILE, "w", encoding="utf-8") as f:
        json.dump(movies, f, ensure_ascii=False, indent=2)

def add_movie():
    title = entry_title.get().strip()
    genre = entry_genre.get().strip()
    year = entry_year.get().strip()
    rating = entry_rating.get().strip()

    if not title or not genre or not year or not rating:
        messagebox.showerror("Ошибка", "Все поля обязательны для заполнения!")
        return

    if not year.isdigit():
        messagebox.showerror("Ошибка", "Год должен быть числом!")
        return

    if not (rating.replace('.', '', 1).isdigit() and 0 <= float(rating) <= 10):
        messagebox.showerror("Ошибка", "Рейтинг должен быть числом от 0 до 10!")
        return

    movie = {"title": title, "genre": genre, "year": year, "rating": rating}
    movies.append(movie)
    save_movies(movies)
    update_table()

def update_table(filter_genre=None, filter_year=None):
    for i in tree.get_children():
        tree.delete(i)
    for movie in movies:
        if filter_genre and movie["genre"].lower() != filter_genre.lower():
            continue
        if filter_year and movie["year"] != filter_year:
            continue
        tree.insert("", "end", values=(movie["title"], movie["genre"], movie["year"], movie["rating"]))

def on_filter():
    genre = combo_genre.get()
    year = combo_year.get()
    update_table(genre if genre != "Все" else None, year if year != "Все" else None)

# Загрузка данных
movies = load_movies()

# Создание окна
root = tk.Tk()
root.title("Movie Library")
root.geometry("800x500")

# Ввод данных
tk.Label(root, text="Название:").grid(row=0, column=0, padx=5, pady=5)
entry_title = tk.Entry(root, width=30)
entry_title.grid(row=0, column=1, padx=5, pady=5)

tk.Label(root, text="Жанр:").grid(row=1, column=0, padx=5, pady=5)
entry_genre = tk.Entry(root, width=30)
entry_genre.grid(row=1, column=1, padx=5, pady=5)

tk.Label(root, text="Год:").grid(row=2, column=0, padx=5, pady=5)
entry_year = tk.Entry(root, width=10)
entry_year.grid(row=2, column=1, sticky="w", padx=5, pady=5)

tk.Label(root, text="Рейтинг:").grid(row=3, column=0, padx=5, pady=5)
entry_rating = tk.Entry(root, width=10)
entry_rating.grid(row=3, column=1, sticky="w", padx=5, pady=5)

tk.Button(root, text="Добавить фильм", command=add_movie).grid(row=4, column=0, columnspan=2, pady=10)

# Фильтрация
tk.Label(root, text="Фильтр по жанру:").grid(row=5, column=0, padx=5, pady=5)
genres = sorted({m["genre"] for m in movies} | {"Все"})
combo_genre = ttk.Combobox(root, values=genres, state="readonly")
combo_genre.current(0)
combo_genre.grid(row=5, column=1, padx=5, pady=5)

tk.Label(root, text="Фильтр по году:").grid(row=6, column=0, padx=5, pady=5)
years = sorted({m["year"] for m in movies} | {"Все"})
combo_year = ttk.Combobox(root, values=years, state="readonly")
combo_year.current(0)
combo_year.grid(row=6, column=1, padx=5, pady=5)
