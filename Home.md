# z1
## Создать окно с двумя QLineEdit и кнопкой QPushButton. При нажатии на кнопку текст из первого поля должен отображаться во втором.


  
    import sys
    from PyQt6.QtWidgets import QApplication, QMainWindow
    from z1 import Ui_MainWindow  # Импортируем Ui_MainWindow
    
    class MainWindow(QMainWindow):
        def __init__(self):
            super().__init__()
            self.ui = Ui_MainWindow()
            self.ui.setupUi(self)
            self.ui.pushButton.clicked.connect(self.copy_text)
    
        def copy_text(self):
            self.ui.lineEdit_2.setText(self.ui.lineEdit.text())
    
    app = QApplication(sys.argv)
    window = MainWindow()
    window.show()
    sys.exit(app.exec())


***


# z2-4
## Разработать окно, в котором три кнопки расположены в столбик (QVBoxLayout), а под ними метка, показывающая, какая кнопка нажата. Создать приложение на основе QMainWindow с меню «Файл» → «О программе». При выборе пункта показывать окно QMessageBox с описанием.




    
    import sys
    from PyQt6.QtWidgets import QApplication, QMainWindow, QMessageBox
    from PyQt6.QtGui import QStandardItemModel, QStandardItem
    from z2 import Ui_MainWindow  # Импортируем дизайн
    
    class MainWindow(QMainWindow):
        def __init__(self):
            super().__init__()
            self.ui = Ui_MainWindow()
            self.ui.setupUi(self)
    
            # Модель для ListView (чтобы добавлять текст)
            self.model = QStandardItemModel()
            self.ui.listView.setModel(self.model)
    
            # Подключаем кнопки
            self.ui.pushButton.clicked.connect(lambda: self.add_click("1"))
            self.ui.pushButton_2.clicked.connect(lambda: self.add_click("2"))
            self.ui.pushButton_3.clicked.connect(lambda: self.add_click("3"))
    
            menubar = self.menuBar()
            file_menu = menubar.addMenu("Файл")
    
            # Создаем пункт "О программе"
            about_action = file_menu.addAction("О программе")
            about_action.triggered.connect(self.show_about)
    
        def add_click(self, btn_text):
            item = QStandardItem(f"Нажата кнопка: {btn_text}")
            self.model.appendRow(item)
            # Прокрутка вниз (опционально)
            self.ui.listView.scrollToBottom()
    
        def show_about(self):
            QMessageBox.information(self, "О программе", "Напишу здесь что-то")
    
    
    # Запуск
    app = QApplication(sys.argv)
    window = MainWindow()
    window.show()
    sys.exit(app.exec())




***

# z3-5

## Создать форму с полями «Имя», «Возраст», «Email» и кнопкой «Показать». При нажатии выводить введённые данные в QLabel.Сделать окно с кнопкой и полем ввода. Применить setStyleSheet() для изменения цвета кнопки при наведении и оформления поля ввода

    import sys
    from PyQt6.QtWidgets import QApplication, QMainWindow, QLabel, QAction
    from z3 import Ui_MainWindow  # ваш класс UI
    
    class MainWindow(QMainWindow):
        def __init__(self):
            super().__init__()
            self.ui = Ui_MainWindow()
            self.ui.setupUi(self)
    
            # Создаем QLabel для вывода результата
            self.result_label = QLabel(self)
            self.result_label.setGeometry(20, 200, 280, 100)
            self.result_label.setWordWrap(True)
    
            # Настраиваем стиль для кнопки
            self.ui.pushButton.setStyleSheet("""
                QPushButton {
                    background-color: lightgray;
                    border: 2px solid gray;
                    border-radius: 5px;
                }
                QPushButton:hover {
                    background-color: #87CEFA;
                }
            """)
    
            # Настраиваем стиль для полей ввода
            style_input = """
                QLineEdit {
                    border: 1px solid gray;
                    border-radius: 3px;
                    padding: 2px;
                }
                QLineEdit:focus {
                    border: 2px solid #87CEFA;
                }
            """
            self.ui.lineEdit.setStyleSheet(style_input)
            self.ui.lineEdit_2.setStyleSheet(style_input)
            self.ui.lineEdit_3.setStyleSheet(style_input)
    
            # Создаем панель инструментов
            self.toolbar = self.addToolBar("Main Toolbar")
            save_action = QAction("Сохранить", self)
            self.toolbar.addAction(save_action)
    
            # Создаем статус-бар
            self.statusBar()
    
            # Подключение сигналов
            self.ui.pushButton.clicked.connect(self.show_data)
            save_action.triggered.connect(self.save)
    
        def show_data(self):
            name = self.ui.lineEdit.text()
            age = self.ui.lineEdit_2.text()
            email = self.ui.lineEdit_3.text()
    
            display_text = f"Имя: {name}\nВозраст: {age}\nEmail: {email}"
            self.result_label.setText(display_text)
    
        def save(self):
            # Выводим сообщение в статус-бар
            self.statusBar().showMessage("Сохранено", 2000)  # сообщение исчезнет через 2 секунды
    
    app = QApplication(sys.argv)
    window = MainWindow()
    window.show()
    sys.exit(app.exec())



***

# z6-7
## Добавить к QMainWindow панель инструментов с кнопкой «Сохранить» и статус-бар. При нажатии выводить сообщение «Сохранено». Создать окно с меткой. При нажатии клавиш W, A, S, D метка должна показывать направление («Вверх», «Влево» и т.д.).

    import sys
    from PyQt6.QtWidgets import QApplication, QMainWindow, QLabel, QToolBar, QPushButton
    from PyQt6.QtCore import Qt
    
    class MainWindow(QMainWindow):
        def __init__(self):
            super().__init__()
            self.setWindowTitle("Пример с клавишами")
            self.resize(400, 300)
    
            # Создаем панель инструментов
            self.toolbar = QToolBar()
            self.addToolBar(self.toolbar)
    
            # Создаем кнопку "Сохранить" и добавляем ее на панель
            save_button = QPushButton("Сохранить")
            self.toolbar.addWidget(save_button)
    
            # Создаем статус-бар
            self.statusBar()
    
            # Создаем метку для вывода результата
            self.result_label = QLabel(self)
            self.result_label.setGeometry(20, 50, 360, 100)
            self.result_label.setWordWrap(True)
    
            # Создаем метку для направления
            self.direction_label = QLabel("Нажмите W, A, S, D для направления", self)
            self.direction_label.setGeometry(20, 160, 360, 30)
    
            # Подключаем сигнал на кнопку
            save_button.clicked.connect(self.save)
    
        def save(self):
            self.statusBar().showMessage("Сохранено", 2000)  # сообщение исчезнет через 2 секунды
    
        def keyPressEvent(self, event):
            # Обработка нажатий клавиш
            key = event.key()
            if key == Qt.Key.Key_W:
                self.direction_label.setText("Вверх")
            elif key == Qt.Key.Key_S:
                self.direction_label.setText("Вниз")
            elif key == Qt.Key.Key_A:
                self.direction_label.setText("Влево")
            elif key == Qt.Key.Key_D:
                self.direction_label.setText("Вправо")
            else:
                super().keyPressEvent(event)
    
    app = QApplication(sys.argv)
    window = MainWindow()
    window.show()
    sys.exit(app.exec())


***

# z8
## Реализовать цифровые часы с использованием QTimer, обновляющиеся каждую секунду

    import sys
    from PyQt6.QtWidgets import QApplication, QMainWindow, QLabel
    from PyQt6.QtCore import QTimer, QTime, Qt
    
    class MainWindow(QMainWindow):
        def __init__(self):
            super().__init__()
            self.setWindowTitle("Цифровые часы")
            self.resize(300, 100)
    
            # Создаем метку для отображения времени
            self.clock_label = QLabel(self)
            self.clock_label.setGeometry(50, 20, 200, 50)
            self.clock_label.setAlignment(Qt.AlignmentFlag.AlignCenter)
            self.clock_label.setStyleSheet("font-size: 24px;")
    
            # Создаем таймер
            self.timer = QTimer(self)
            self.timer.timeout.connect(self.update_time)
            self.timer.start(1000)  # обновление каждую секунду
    
            # Обновляем время при старте
            self.update_time()
    
        def update_time(self):
            current_time = QTime.currentTime()
            time_text = current_time.toString("hh:mm:ss")
            self.clock_label.setText(time_text)
    
    app = QApplication(sys.argv)
    window = MainWindow()
    window.show()
    sys.exit(app.exec())

***

# z9
## Создать окно с таблицей (QTableWidget) 3×3 и кнопками: «Добавить строку», «Удалить строку». Реализовать их работу.

    import sys
    from PyQt6.QtWidgets import QApplication, QMainWindow, QWidget, QVBoxLayout, QHBoxLayout, QTableWidget, QPushButton
    
    class MainWindow(QMainWindow):
        def __init__(self):
            super().__init__()
            self.setWindowTitle("Таблица 3x3 с управлением")
            self.resize(400, 300)
    
            # Основной виджет и компоновка
            central_widget = QWidget()
            self.setCentralWidget(central_widget)
            main_layout = QVBoxLayout()
            central_widget.setLayout(main_layout)
    
            # Создаем таблицу 3x3
            self.table = QTableWidget(3, 3)
            main_layout.addWidget(self.table)
    
            # Создаем кнопки
            button_layout = QHBoxLayout()
    
            self.add_button = QPushButton("Добавить строку")
            self.delete_button = QPushButton("Удалить строку")
    
            button_layout.addWidget(self.add_button)
            button_layout.addWidget(self.delete_button)
    
            main_layout.addLayout(button_layout)
    
            # Подключаем сигналы к слотам
            self.add_button.clicked.connect(self.add_row)
            self.delete_button.clicked.connect(self.delete_row)
    
        def add_row(self):
            row_position = self.table.rowCount()
            self.table.insertRow(row_position)
    
        def delete_row(self):
            current_row = self.table.currentRow()
            if current_row != -1:
                self.table.removeRow(current_row)
    
    app = QApplication(sys.argv)
    window = MainWindow()
    window.show()
    sys.exit(app.exec())

***
# z10
## Создать и открыть базу данных library.db, таблицу books (id, title, author). Добавить 2 записи через QSqlQuery.
import sys
    import MySQLdb as mdm
    
    conn = mdm.connect(host = 'localhost', user='root',password = 'root', database = 'library')
    cursor = conn.cursor()
    
    cursor.execute('insert into books (title, author) values ("ABC","VOLDIN"),("FROL","FROLOV")')
    results = cursor.fetchall()
    conn.commit()

***
# z11
## Подключить базу library.db, отобразить таблицу books в QTableView с помощью QSqlTableModel

    import sys
    import MySQLdb as mdm
    from PyQt6 import QtWidgets,QtCore,QtGui
    from z_11 import Ui_MainWindow
    
    
    conn = mdm.connect(host = 'localhost', user = 'root', password = 'root', database = 'library')
    cursor = conn.cursor()
    
    class Main(QtWidgets.QMainWindow):
        def __init__(self):
            super().__init__()
            self.ui = Ui_MainWindow()
            self.ui.setupUi(self)
            self.ui.pushButton.clicked.connect(self.view)
    
    
        def view(self):
            cursor.execute('select * from books')
            results = cursor.fetchall()
            models = QtGui.QStandardItemModel()
            for row in results:
                a = []
                for item in row:
                    a.append(QtGui.QStandardItem(str(item)))
                models.appendRow(a)
            self.ui.tableView.setModel(models)
            v = self.ui.tableView.verticalHeader()
            v.setSectionResizeMode(QtWidgets.QHeaderView.ResizeMode.Stretch)
            v.setStretchLastSection(True)
            h = self.ui.tableView.horizontalHeader()
            h.setSectionResizeMode(QtWidgets.QHeaderView.ResizeMode.Stretch)
            h.setStretchLastSection(True)
    
    if __name__ == '__main__':
        app = QtWidgets.QApplication(sys.argv)
        window = Main()
        window.show()
        sys.exit(app.exec())

***

# z12
## Реализовать окно с полями title, author и кнопками «Добавить» и «Удалить» (по ID). Изменения выполняются через QSqlQuery
    import sys
    import MySQLdb as mdm
    from PyQt6 import QtWidgets,QtCore,QtGui
    from Z_12 import Ui_MainWindow
    
    
    conn = mdm.connect(host = 'localhost', user = 'root', password = 'root', database = 'library')
    cursor = conn.cursor()
    
    class Main(QtWidgets.QMainWindow):
        def __init__(self):
            super().__init__()
            self.ui = Ui_MainWindow()
            self.ui.setupUi(self)
            self.ui.pushButton_2.clicked.connect(self.dell)
            self.ui.pushButton.clicked.connect(self.add)
    
        def add(self):
            a_author = self.ui.lineEdit.text().strip()
            a_title = self.ui.lineEdit_2.text().strip()
            cursor.execute('insert into books (author,title) values (%s,%s)',(a_author,a_title))
            cursor.fetchall()
            conn.commit()
    
        def dell(self):
            d_id = self.ui.lineEdit_3.text().strip()
            cursor.execute('delete from books where id_b = %s',(d_id))
            cursor.fetchall()
            conn.commit()
    
    if __name__ == '__main__':
        app = QtWidgets.QApplication(sys.argv)
        window = Main()
        window.show()
        sys.exit(app.exec())
***
# z13
## Реализовать окно с кнопкой «Запуск» и меткой. Поток считает от 1 до 10, обновляя метку каждую секунду
    import sys
    import time
    from PyQt6.QtWidgets import QApplication, QWidget, QVBoxLayout, QPushButton, QLabel
    from PyQt6.QtCore import QThread, pyqtSignal
    
    class CounterThread(QThread):
        update_signal = pyqtSignal(int)
    
        def run(self):
            for i in range(1, 11):
                self.update_signal.emit(i)
                time.sleep(1)
    
    class MainWindow(QWidget):
        def __init__(self):
            super().__init__()
            self.setWindowTitle("Пример с QThread")
            self.resize(300, 100)
    
            self.layout = QVBoxLayout()
    
            self.label = QLabel("Запуск")
            self.layout.addWidget(self.label)
    
            self.button = QPushButton("Запуск")
            self.layout.addWidget(self.button)
    
            self.setLayout(self.layout)
    
            self.thread = None
    
            self.button.clicked.connect(self.start_thread)
    
        def start_thread(self):
            self.thread = CounterThread()
            self.thread.update_signal.connect(self.update_label)
            self.thread.finished.connect(self.thread.deleteLater)
            self.thread.start()
    
        def update_label(self, value):
            self.label.setText(f"Счёт: {value}")
    
    if __name__ == "__main__":
        app = QApplication(sys.argv)
        window = MainWindow()
        window.show()
        sys.exit(app.exec())

***
# z14
## Создать поток, который выполняет длительную задачу (например, счётчик с задержкой). По завершении поток посылает сигнал, обновляющий метку «Готово».
    from PyQt6.QtWidgets import QApplication, QWidget, QVBoxLayout, QPushButton, QLabel
    from PyQt6.QtCore import QThread, pyqtSignal
    import time
    
    class Worker(QThread):
        # Создаем сигнал, который будет посылать сообщение о завершении
        finished_signal = pyqtSignal()
    
        def run(self):
            # Длительная задача: счет с задержкой
            for i in range(5):
                print(f"Считаю: {i}")
                time.sleep(1)  # задержка 1 секунда
            # После завершения работы посылаем сигнал
            self.finished_signal.emit()
    
    class MainWindow(QWidget):
        def __init__(self):
            super().__init__()
            self.setWindowTitle("Поток с сигналом")
            self.layout = QVBoxLayout()
    
            self.button = QPushButton("Запустить задачу")
            self.label = QLabel("Готово")
    
            self.layout.addWidget(self.button)
            self.layout.addWidget(self.label)
            self.setLayout(self.layout)
    
            self.button.clicked.connect(self.start_long_task)
    
            self.worker = Worker()
            self.worker.finished_signal.connect(self.task_finished)
    
        def start_long_task(self):
            self.label.setText("Выполняется...")
            self.worker.start()
    
        def task_finished(self):
            self.label.setText("Готово!")
    
    app = QApplication([])
    window = MainWindow()
    window.show()
    app.exec()

***
# z15
## Создать окно с меткой. При клике мыши на окне метка должна показывать координаты клика
    from PyQt6.QtWidgets import QApplication, QWidget, QLabel, QVBoxLayout
    from PyQt6.QtCore import Qt
    
    class MainWindow(QWidget):
        def __init__(self):
            super().__init__()
            self.setWindowTitle("Координаты клика")
            self.resize(400, 300)
    
            self.layout = QVBoxLayout()
    
            self.label = QLabel("Кликните по окну")
            self.label.setAlignment(Qt.AlignmentFlag.AlignCenter)
    
            self.layout.addWidget(self.label)
            self.setLayout(self.layout)
    
        def mousePressEvent(self, event):
            # Получение координат клика
            x = event.position().x()
            y = event.position().y()
            # Обновление текста метки
            self.label.setText(f"координаты клика: ({x:.0f}, {y:.0f})")
    
    app = QApplication([])
    window = MainWindow()
    window.show()
    app.exec()

***
# DB library
     create database library;
     use library;
     create table books (id_b int primary key auto_increment, title varchar(255), author varchar(255));
     select * from books;