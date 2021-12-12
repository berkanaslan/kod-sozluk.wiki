# Init -> 0.0.1-SNAPSHOT

```
CREATE TABLE `user`
(
    `id`                 bigint       NOT NULL AUTO_INCREMENT,
    `created_by`         varchar(255) DEFAULT NULL,
    `creation_date`      datetime(6)  DEFAULT NULL,
    `last_modified_by`   varchar(255) DEFAULT NULL,
    `last_modified_date` datetime(6)  DEFAULT NULL,
    `blocked`            bit(1)       NOT NULL,
    `email`              varchar(255) DEFAULT NULL,
    `enabled`            bit(1)       NOT NULL,
    `first_name`         varchar(255) DEFAULT NULL,
    `last_name`          varchar(255) DEFAULT NULL,
    `password`           varchar(255) NOT NULL,
    `role`               varchar(255) DEFAULT NULL,
    `username`           varchar(255) NOT NULL,
    PRIMARY KEY (`id`),
    UNIQUE KEY `UK_sb8bbouer5wak8vyiiy4pf2bx` (`username`),
    KEY `IDXsb8bbouer5wak8vyiiy4pf2bx` (`username`)
) ENGINE = InnoDB
  AUTO_INCREMENT = 2
  DEFAULT CHARSET = utf8mb4
  COLLATE = utf8mb4_0900_ai_ci
```