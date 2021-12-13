# Init -> 0.0.1-SNAPSHOT

```
create table user
(
    id                 bigint auto_increment
        primary key,
    created_by         varchar(255) null,
    creation_date      datetime(6)  null,
    last_modified_by   varchar(255) null,
    last_modified_date datetime(6)  null,
    blocked            bit          not null,
    email              varchar(255) not null,
    enabled            bit          not null,
    first_name         varchar(255) not null,
    last_name          varchar(255) not null,
    password           varchar(255) not null,
    role               varchar(255) not null,
    username           varchar(255) not null,
    constraint UK_ob8kqyqqgmefl0aco34akdtpe
        unique (email),
    constraint UK_sb8bbouer5wak8vyiiy4pf2bx
        unique (username)
);

create index IDXsb8bbouer5wak8vyiiy4pf2bx
    on user (username);
```
```
create table topic
(
    id                 bigint auto_increment
        primary key,
    created_by         varchar(255) null,
    creation_date      datetime(6)  null,
    last_modified_by   varchar(255) null,
    last_modified_date datetime(6)  null,
    name               varchar(255) not null
);

create index IDXivq8t0qrwyq6kp0bg5jwsr14y
    on topic (id, name);

create index IDXmbunn9erv8nmf5lk1r2nu0nex
    on topic (name);
```
```
create table user_favorite_entries
(
    user_id             bigint not null,
    favorite_entries_id bigint not null,
    constraint FKbaso378i44qntlp3annxhg6uf
        foreign key (favorite_entries_id) references entry (id),
    constraint FKbfai82j4trf87b7h8lhduynfe
        foreign key (user_id) references user (id)
);
```
```
create table entry
(
    id                 bigint auto_increment
        primary key,
    created_by         varchar(255)  null,
    creation_date      datetime(6)   null,
    last_modified_by   varchar(255)  null,
    last_modified_date datetime(6)   null,
    favorites_count    int           not null,
    message            varchar(2048) not null,
    topic_id           bigint        null,
    constraint FKc8wa3ykgbatbmvlmakws8adfc
        foreign key (topic_id) references topic (id)
);
```
```
create table entry_favorites
(
    entry_id     bigint not null,
    favorites_id bigint not null,
    constraint FK5jb4qe79sd14yfmgnrn60xxeb
        foreign key (favorites_id) references user (id),
    constraint FKk9lc0njl373x291id27ry9kp1
        foreign key (entry_id) references entry (id)
);
```