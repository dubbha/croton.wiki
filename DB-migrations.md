This is some kind of howto migrate DB in our project using typeorm.

List of some DB changes:
* field rename
* add a new field
* remove field
* add new table

For example, we have a simple user entity.

`@Entity()`
`export default class User {`
  `@PrimaryGeneratedColumn()`
  `public id: string;`

  `@Column()`
  `public firstName: string;`

  `@Column()`
  `public lastName: string;`

  `@Column()`
  `public email: string;`

  `@Column()`
  `public password: string;`

  `@Column()`
  `public status: string;`

  `@Column({ update: false, nullable: true })`
  `public facebookId?: string;`
`}`
And we want to change field name from 'facebookId' to 'facebookId1'.
**First step** - do changes in code.
**Second step** - run npm script `migration:generate:windows`. This command will generate a new migration file in the migrations folder. `{TIMESTAMP}-migration.ts`
The file will contain a few variants of DB changes.
`import {MigrationInterface, QueryRunner} from "typeorm";`

`export class migration1594505571213 implements MigrationInterface {`
    `name = 'migration1594505571213'`

    `public async up(queryRunner: QueryRunner): Promise<void> {`
        `await queryRunner.query(`ALTER TABLE "user" RENAME COLUMN "facebookId1" TO "facebookId"`);`
        `await queryRunner.query(`ALTER TABLE "user" RENAME COLUMN "facebookId" TO "facebookId1"`);`
        `await queryRunner.query(`ALTER TABLE "user" DROP COLUMN "facebookId1"`);`
        `await queryRunner.query(`ALTER TABLE "user" ADD "facebookId" character varying`);`
        `await queryRunner.query(`ALTER TABLE "user" ADD "facebookId1" character varying`);`
    `}`

    `public async down(queryRunner: QueryRunner): Promise<void> {`
        `await queryRunner.query(`ALTER TABLE "user" DROP COLUMN "facebookId1"`);`
        `await queryRunner.query(`ALTER TABLE "user" DROP COLUMN "facebookId"`);`
        `await queryRunner.query(`ALTER TABLE "user" ADD "facebookId1" character varying`);`
        `await queryRunner.query(`ALTER TABLE "user" RENAME COLUMN "facebookId1" TO "facebookId"`);`
        `await queryRunner.query(`ALTER TABLE "user" RENAME COLUMN "facebookId" TO "facebookId1"`);`
    `}`

`}`

On this step we need to left only needed stings, that connected with our code changes, the finalized file will look like:
`import {MigrationInterface, QueryRunner} from "typeorm";`

`export class migration1594505571213 implements MigrationInterface {`
    `name = 'migration1594505571213'`

    `public async up(queryRunner: QueryRunner): Promise<void> {`
        `await queryRunner.query(`ALTER TABLE "user" RENAME COLUMN "facebookId" TO "facebookId1"`);`
    `}`

    `public async down(queryRunner: QueryRunner): Promise<void> {`
        `await queryRunner.query(`ALTER TABLE "user" RENAME COLUMN "facebookId1" TO "facebookId"`);`
    `}`

`}`
**Third step** - run npm script `migration:run:windows`. This command will invoke the migration process.
**Fourth step** - Check changes in DB, if everything is ok, commit your changes and add new migration file, if everything is fine, run `migration:revert:windows`.
**Fives step** - Enjoy!