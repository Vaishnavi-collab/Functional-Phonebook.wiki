from tkinter import *
import sqlite3
from tkinter import messagebox

con = sqlite3.connect('database.db')
cur = con.cursor()

class Update(Toplevel):
    def __init__(self, person_id) :
        Toplevel.__init__(self)
        
        self.geometry('650x650+600+200')
        self.title('Update Contact')
        self.resizable(False, False)

        query = "select * from phonebook where person_id = '{}'".format(person_id)
        result = cur.execute(query).fetchone()
        print(result)
        self.person_id = person_id

        person_name = result[1]
        person_email = result[2]
        person_phone = result[3]
        person_address = result[4]

        #frames
        self.top = Frame(self, height = 150, bg = '#d7ccdb')
        self.top.pack(fill=X)
        
        self.bottom = Frame(self, height = 500, bg = '#753241')
        self.bottom.pack(fill = X)
        
        #top frame design
        self.top_image = PhotoImage(file = r'C:\Users\pc\Functional Phonebook\update.png')
        self.top_image_label = Label(self.top, image = self.top_image, bg = 'white')
        self.top_image_label.place(x = 120, y = 40)
        
        self.heading = Label(self.top, text = 'Update Contact', font = 'cambria 25 bold', fg = '#3b8076')
        self.heading.place(x = 250, y = 50)

        #name
        self.label_name = Label(self.bottom, text="  Name ", font='cambria 18 bold', fg='#57513f', bg='white')
        self.label_name.place(x=50, y=50)

        self.entry_name = Entry(self.bottom, width=50, bd=5)
        self.entry_name.insert(0, person_name)
        self.entry_name.place(x=200, y=50)

        #email
        self.label_email = Label(self.bottom, text=" E-Mail ", font='cambria 18 bold', fg='#57513f', bg='white')
        self.label_email.place(x=50, y=100)

        self.entry_email = Entry(self.bottom, width=50, bd=5)
        self.entry_email.insert(0, person_email)
        self.entry_email.place(x=200, y=100)

        #address
        self.label_address = Label(self.bottom, text=" Address ", font='cambria 18 bold', fg='#57513f', bg='white')
        self.label_address.place(x=50, y=150)

        self.entry_address = Entry(self.bottom, width=50, bd=5)
        self.entry_address.insert(0, person_address)
        self.entry_address.place(x=200, y=150)

        #phone
        self.label_phone = Label(self.bottom, text="Contact No.", font='cambria 18 bold', fg='#57513f', bg='white')
        self.label_phone.place(x=50, y=200)

        self.entry_phone = Entry(self.bottom, width=50, bd=5)
        self.entry_phone.insert(0, person_phone)
        self.entry_phone.place(x=200, y=200)

        #button
        button = Button(self.bottom, text=" Update Contact ", font='cambria 20 bold', fg='#3b8076', bg='white', command=self.update_people)
        button.place(x=250, y=380)

    def update_people(self):
        id = self.person_id
        name = self.entry_name.get()
        email = self.entry_email.get()
        phone = self.entry_phone.get()
        address = self.entry_address.get()

        query = "update phonebook set person_name = '{}', person_email = '{}', person_phone = '{}', person_address = '{}' where person_id = '{}'".format(name, email, phone, address, id)

        try:
            cur.execute(query)
            con.commit()
            messagebox.showinfo("Success","Contact Updated!!")

        except Exception as e:
            print(e)