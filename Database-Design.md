# Database Design
## Data Models

All of the tables in our database are made using [TypeORM](https://typeorm.io/).
Here is a schematic overview of the data and relations in our database:

![Data Models](https://github.com/SELab-2/Dwengo-2/blob/main/backend/src/infrastructure/database/dwengo_database.drawio.svg)

Here is an example of an actual implementation of one of these tables.
This is the assignment table:
```js

@Entity()
export class AssignmentTypeORM {
    @PrimaryGeneratedColumn("uuid")
    id!: string;

    @ManyToOne(() => ClassTypeORM, { cascade: true, onDelete: "CASCADE" })
    @JoinColumn({ name: "class_id" })
    class!: ClassTypeORM;

    @Column({ type: "varchar", length: 100 }) // In the Dwengo API docs a uuid is a string
    learning_path_id!: string; // uuid of corresponding learning path

    @Column({ type: "date" })
    start!: Date;

    @Column({ type: "date" })
    deadline!: Date;

    @Column({ type: "varchar" })
    name!: string;

    @Column({ type: "text" })
    extra_instructions!: string;
}
```

## Migrations and Seeding

<!-- TODO: explain how the database schema is managed and populated -->

## Repository Pattern

The database is the lowest layer in our backend. We use multiple layers that are stacked on top of each other to manipulate the database.
This is the repository pattern we use:

```
Repositories <-> Data sources <-> Database
```

The repositories use the datasources and the data sources manipulate the database.
