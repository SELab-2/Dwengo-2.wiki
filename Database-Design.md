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

the `DatasourceConnectionSettings` keeps connection info like port, username, password, ...
The entities (tables we want in our database) are also included in the `DatasourceConnectionSettings`
```js
export class DatasourceTypeORMConnectionSettingsFactory {
    public static createDatasourceTypeORMConnectionSettings(
        type: string,
        port: number,
        username: string,
        password: string,
        database: string,
        synchronize: boolean = false,
        logging: boolean = false,
        host: string = "database",
        dropschema: boolean = false,
        poolSize: number = 15,

        entities: any[] = [
            UserTypeORM,
            JoinCodeTypeORM,
            JoinRequestTypeORM,
            ClassTypeORM,
            GroupTypeORM,
            AssignmentTypeORM,
            QuestionThreadTypeORM,
            MessageTypeORM,
            SubmissionTypeORM,
            TaskTypeORM,
        ],
    ): DatasourceTypeORMConnectionSettings {
        return new DatasourceTypeORMConnectionSettings(
            type,
            host,
            port,
            username,
            password,
            database,
            synchronize,
            logging,
            dropschema,
            poolSize,
            entities,
        );
    }
}
```
The entities that are present in the data source connection settings, are created in the database.

The same `DatasourceConnectionSettings` are also used to query on the database.

<!-- TODO: explain how the database schema is managed and populated -->

## Repository Pattern

The database is the lowest layer in our backend. We use multiple layers that are stacked on top of each other to manipulate the database.
This is the repository pattern we use:

```
Repositories <-> Data sources <-> Database
```

The repositories use the datasources and the data sources manipulate the database.
Here is an example.
```js
export class ClassRepositoryTypeORM extends IClassRepository {
    //...
    public async create(newClass: Class): Promise<Class> {
        return await this.datasourceClass.createClass(newClass);
    }
    //...
}
```
When the `create` method in the class repository is called,
this method calls the `createClass` method of the class data source:
```js

export class DatasourceClassTypeORM extends DatasourceTypeORM {
    //...
    public async createClass(newClass: Class): Promise<Class> {
        const datasource = await DatasourceTypeORM.datasourcePromise;

        const teacherModel: UserTypeORM | null = await datasource
            .getRepository(UserTypeORM)
            .findOne({ where: { id: newClass.teacherId, role: UserType.TEACHER } });

        if (!teacherModel) {
            throw new EntityNotFoundError(`Teacher with id ${newClass.teacherId} not found`);
        }

        let classModel: ClassTypeORM = await datasource.getRepository(ClassTypeORM).create({
            name: newClass.name,
            description: newClass.description,
            targetAudience: newClass.targetAudience,
            members: [teacherModel], // Adds the teacher to the class
        });

        classModel = await datasource.getRepository(ClassTypeORM).save(classModel);

        return classModel.toClassEntity();
    }
    //...
}
```
The `createClass` method of the class datasource is a query in the database.
