Member
{
id,
first_name,
last_name,
nick_name,
email[optional],
age,
group
};

Group
{
id,
name,
list<Member>
}