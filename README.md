import flet as ft


class WelcomeText(ft.Stack):

    def __init__(self):
        super().__init__(
            controls=[
                # Обводка (чёрный)
                ft.Text(
                    value="WELCOME! Заполните форму ниже",
                    size=40,
                    weight=ft.FontWeight.BOLD,
                    text_align=ft.TextAlign.CENTER,
                    style=ft.TextStyle(
                        foreground=ft.Paint(
                            color=ft.Colors.BLACK,
                            stroke_width=6,
                            style=ft.PaintingStyle.STROKE,
                        )
                    ),
                ),
                # Основной текст (фиолетовый)
                ft.Text(
                    value="WELCOME! Заполните форму ниже",
                    size=40,
                    weight=ft.FontWeight.BOLD,
                    color=ft.Colors.PURPLE_500,
                    text_align=ft.TextAlign.CENTER,
                ),
            ],
            alignment=ft.Alignment(0, 0),
        )


class UserForm(ft.Column):
    # форма ввода данных

    def __init__(self):
        super().__init__(
            controls=[
                ft.TextField(
                    label="Name",
                    autofill_hints=ft.AutofillHint.NAME,
                    width=420,
                    border_radius=8,
                ),
                ft.TextField(
                    label="Age",
                    autofill_hints=ft.AutofillHint.BIRTHDAY,  # более корректный hint
                    width=420,
                    border_radius=8,
                ),
                ft.TextField(
                    label="Phone Number",
                    autofill_hints=ft.AutofillHint.TELEPHONE_NUMBER,
                    width=420,
                    border_radius=8,
                ),
                ft.TextField(
                    label="Street Address",
                    autofill_hints=ft.AutofillHint.FULL_STREET_ADDRESS,
                    width=420,
                    border_radius=8,
                ),
                ft.TextField(
                    label="Email",
                    autofill_hints=ft.AutofillHint.EMAIL,
                    width=420,
                    border_radius=8,
                ),
            ],
            spacing=16,
            horizontal_alignment=ft.CrossAxisAlignment.CENTER,
        )


class MainApp:
    """Главный класс приложения"""

    def __init__(self, page: ft.Page):
        self.page = page
        self.setup_page()
        self.build_ui()

    def setup_page(self):
        self.page.title = "My APP"
        self.page.theme_mode = ft.ThemeMode.DARK
        self.page.horizontal_alignment = ft.CrossAxisAlignment.CENTER
        self.page.vertical_alignment = ft.MainAxisAlignment.START
        self.page.padding = 20
        self.page.scroll = ft.ScrollMode.AUTO
        self.page.window.width = 480
        self.page.window.height = 800
        self.page.window.resizable = False

    def toggle_theme(self, e):
        # переключение темы
        self.page.theme_mode = (
            ft.ThemeMode.LIGHT
            if self.page.theme_mode == ft.ThemeMode.DARK
            else ft.ThemeMode.DARK
        )
        self.page.update()

    def build_ui(self):
        # Кнопка смены темы
        theme_row = ft.Row(
            controls=[
                ft.IconButton(
                    icon=ft.Icons.STAR,
                    on_click=self.toggle_theme,
                    tooltip="Сменить тему",
                )
            ],
            alignment=ft.MainAxisAlignment.END,
        )


        # Основное содержимое
        main_content = ft.Column(
            controls=[
                ft.SafeArea(content=WelcomeText()),
                ft.Container(height=30),
                UserForm(),
                ft.Container(height=30),
                ft.CupertinoFilledButton(
                    content=ft.Text("Далее", size=18, weight=ft.FontWeight.W_600),
                    opacity_on_click=0.3,
                    width=420,
                    on_click=lambda _: print("CupertinoFilledButton clicked!"),
                ),
            ],
            alignment=ft.MainAxisAlignment.CENTER,
            horizontal_alignment=ft.CrossAxisAlignment.CENTER,
            expand=True,
            spacing=10,
        )

        self.page.add(theme_row, main_content)


def main(page: ft.Page):
    MainApp(page)




     ft.run(main)
