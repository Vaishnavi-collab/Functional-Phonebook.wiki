from tkinter import *
import sqlite3
from tkinter import messagebox
from addpeople import AddPeople
from updatepeople import Update
from displaypeople import Display

con = sqlite3.connect('database.db')
cur = con.cursor()

class MyPeople(Toplevel) :
    def __init__(self) :
        Toplevel.__init__(self)
        
        self.geometry('650x650+600+200')
        self.title('My People')
        self.resizable(False, False)

        #frames
        self.top = Frame(self, height = 150, bg = '#d7ccdb')
        self.top.pack(fill=X)
        
        self.bottom = Frame(self, height = 500, bg = '#964c44' )
        self.bottom.pack(fill = X)
        
        #top frame design
        self.top_image = PhotoImage(file = r'C:\Users\pc\Functional Phonebook\users.png')
        self.top_image_label = Label(self.top, image = self.top_image, bg = 'white')
        self.top_image_label.place(x = 120, y = 40)
        
        self.heading = Label(self.top, text = 'My People', font = 'cambria 25 bold', fg = '#161f2e')
        self.heading.place(x = 250, y = 50)

        self.scrollBar = Scrollbar(self.bottom, orient=VERTICAL)

        self.listBox = Listbox(self.bottom, width = 50, height = 25)
        self.listBox.grid(row=0, column=0, padx=(40,0))
        self.scrollBar.config(command=self.listBox.yview)
        self.listBox.config(yscrollcommand=self.scrollBar.set)

        persons = cur.execute("select * from 'phonebook'").fetchall()
        print(persons)
        count = 0
        for person in persons:
            self.listBox.insert(count, str(person[0]) + ". " + person[1])
            count += 1 
               
        self.scrollBar.grid(row=0, column=1, sticky=N+S)

        #buttons
        btnadd = Button(self.bottom, text=' Add ', width=15, font='cambria 15 bold', fg='#2f3834', bg='white', command=self.add_people)
        btnadd.grid(row=0, column=2, padx=20, pady=10, sticky=N)
        
        btnupdate = Button(self.bottom, text=' Update ', width=15, font='cambria 15 bold', fg='#2f3834', bg='white', command=self.update_function)
        btnupdate.grid(row=0, column=2, padx=20, pady=80, sticky=N)

        btndisplay = Button(self.bottom, text=' Display ', width=15, font='cambria 15 bold', fg='#2f3834', bg='white', command=self.display_function)
        btndisplay.grid(row=0, column=2, padx=20, pady=160, sticky=N)

        btndelete = Button(self.bottom, text=' Delete ', width=15, font='cambria 15 bold', fg='#2f3834', bg='white', command=self.delete_function)
        btndelete.grid(row=0, column=2, padx=20, pady=240, sticky=N)

    def add_people(self):
        add_page = AddPeople()
        self.destroy()

    def update_function(self):
        selected_item = self.listBox.curselection()
        person = self.listBox.get(selected_item)
        person_id = person.split(".")[0]

        updatepage = Update(person_id)

    def display_function(self):
        selected_item = self.listBox.curselection()
        person = self.listBox.get(selected_item)
        person_id = person.split(".")[0]

        displaypage = Display(person_id)

    def delete_function(self):
        selected_item = self.listBox.curselection()
        person = self.listBox.get(selected_item)
        person_id = person.split(".")[0]

        query = "delete from phonebook where person_id = {}".format(person_id)
        answer = messagebox.askquestion("Warning!","Are you sure you wanna delete the contact?")
        if answer == "yes":
            try:
                cur.execute(query)
                con.commit()
                messagebox.showinfo("Success!","Contact Deleted!")
                self.destroy()

            except Exception as e:
                messagebox.showinfo("Info",str(e))