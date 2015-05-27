### User Accounts Created by Quarter

    select
    concat (extract(year from created),' Q',FLOOR((extract(month from created)-1)/3)+1),
    count(distinct id) from users_user group by
    concat (extract(year from created),' Q',FLOOR((extract(month from created)-1)/3)+1)

### User Create Date and Last Login Date

    select
    date(u.created) as create_date,
    date(u.last_login) as last_login_date,
    u.id from users_user u

### User Gender, Age, Firm/Project Associations and Create/Last Login Date

    select
    date(u.created) as create_date,
    date(u.last_login) as last_login_date,
    u.gender,
    u.date_of_birth,
    count(distinct fa.firm_id) as firms,
    count(distinct pa.project_id) as projects
    from users_user u
    left join users_userattribution ua on u.id = ua.user_id
    left join firms_firmattribution fa on ua.object_id = fa.firm_id and ua.content_type_id = 55
    left join projects_projectattribution pa on fa.firm_id = pa.object_id and pa.content_type_id = 55
    where u.date_of_birth is not null
    group by
    date(u.created),
    date(u.last_login),
    u.gender,
    u.date_of_birth

### Firm and Firm Team Member Count

    select
    count(distinct firm_id) as Firms,
    count(distinct object_id) as Users
    from firms_firmattribution where content_type_id = 14

### Firm Team Members Created by Quarter

    select    
    concat (extract(year from created),' Q',FLOOR((extract(month from created)-1)/3)+1),        
    count(distinct object_id) as Users
    from firms_firmattribution where content_type_id = 14
    group by    
    concat (extract(year from created),' Q',FLOOR((extract(month from created)-1)/3)+1)

### Count of Firms and Firm Team Members Associated by Project Typology

    select
    count(distinct fa.firm_id) as Firms,
    count(distinct fa.object_id) as Users
    from firms_firmattribution fa
    join projects_projectattribution pa on fa.firm_id = pa.object_id and pa.content_type_id = 55 and pa.project_id in
    (
    select
    p.id  
    from projects_project p
    join tags_tagattribution ta on ta.object_id = p.id and ta.content_type_id = 33
    join tags_tag t on ta.tag_id = t.id
    where t.text like '%landscape%')
    where fa.content_type_id = 14

