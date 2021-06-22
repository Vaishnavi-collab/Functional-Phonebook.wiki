from tkinter import *
import datetime
from mypeople import MyPeople
from addpeople import AddPeople

date = datetime.datetime.now().date()
date = str(date)

class Application(object) :
    def __init__(self, master) :
        self.master = master
        
        #frames
        self.top = Frame(master, height = 150, bg = '#d7ccdb')
        self.top.pack(fill = X)
        
        self.bottom = Frame(master, height = 500, bg = '#312973' )
        self.bottom.pack(fill = X)
        
        #top frame design
        self.top_image = PhotoImage(file = r'C:\Users\pc\Vaishnavi Chauhan\Phonebook\p.png')
        self.top_image_label = Label(self.top, image = self.top_image, bg = 'white')
        self.top_image_label.place(x = 120, y = 40)
        
        self.heading = Label(self.top, text = 'My Phonebook', font = 'cambria 25 bold', fg = '#a83232')
        self.heading.place(x = 240, y = 50)
        
        self.date_label = Label(self.top, text = "Today's Date: " + date, font = 'cambria 10 bold', fg = '#a83232')
        self.date_label.place(x = 485, y = 125)
        
        #button1: view people
        self.viewButton = Button(self.bottom, text = '  My People   ', font = 'cambria 18 bold', fg = '#de0909', bg = 'white', command = self.my_people)
        self.viewButton.place(x = 263, y = 120)
        
        #button2 : add people
        self.addButton = Button(self.bottom, text = '  Add People  ', font = 'cambria 18 bold', fg = '#de0909', bg = 'white', command=self.addpeoplefunction)
        self.addButton.place(x = 260, y = 220)

    def my_people(self) :
        people = MyPeople()

    def addpeoplefunction(self):
        addpeoplewindow = AddPeople()

        
def main() :
    root = Tk()
    app = Application(root)
    root.title('Phonebook App')
    root.geometry('650x550+350+200')
    root.resizable(False, False)
    root.mainloop()
    
if __name__ == '__main__' :
    main()
