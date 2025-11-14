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


#z2-4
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
