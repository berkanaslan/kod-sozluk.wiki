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