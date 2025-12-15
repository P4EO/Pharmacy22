# Pharmacy22
Аптека
1.SQL
create database pharmacy;
 
create table users(
    id int identity(1,1) primary key,
    userRole varchar(50) not null,
    name varchar(250) not null,
    dob varchar(250) not null,
    mobile bigint not null,
    email varchar(250) not null,
    username varchar(250) unique not null,
    pass varchar(250) not null
);



create table medic(
    id int identity(1,1) primary key,
    mid varchar(250) not null,
    mname varchar(250) not null,
    mnumber varchar(250) not null,
    mDate varchar(250) not null,
    eDate varchar(250) not null,
    quantity bigint not null,
    perUnit bigint not null
);
2.AddUser(Использовать свой пользователь вмето P4EO)
private void txtUsername_TextChanged(object sender, EventArgs e)
{
    query = "select * from users where username='"+txtUsername.Text+"'";
    DataSet ds = fn.getData(query);

    if (ds.Tables[0].Rows.Count == 0)
    {
        pictureBox1.ImageLocation = @"C:\Users\P4EO\Desktop\PharmacyW\Pharmacy\Pharmacy\Resources\yes.png";
    }
    else
    {
        pictureBox1.ImageLocation = @"C:\Users\P4EO\Desktop\PharmacyW\Pharmacy\Pharmacy\Resources\no.png";
    }
 
}
