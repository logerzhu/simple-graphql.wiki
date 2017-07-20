### Table of Contents

-   [SimpleGraphQL](#simplegraphql)
    -   [model](#model-name--string-options--modeloptionconfig---model)
    -   [modelRef](#modelref--name--string---modelref)
    -   [Connection](#connection)
        -   args
        -   connectionType
        -   edgeType
        -   resolve
    -   [ScalarFieldTypes](#scalarfieldtypes)
    -   [build](#buildsequelize--sequelize-models-array--options-buildoptionconfig--graphqlschema)
-   [Model](#model)
    -   [fields](#fields-fieldsstring-fieldtype--model)
    -   [links](#links-linksstring-linkedfieldconfig--model)
    -   [queries](#queries-queriesstringqueryconfig--model)
    -   [mutations](#mutations-mutationsstringmutationconfig--model)
    -   [methods](#methods-methodsstringany--model)
    -   [statics](#statics-staticsstringany--model)
    -   [hasOne](#hasone-confighasoneconfig--model)
    -   [belongsTo](#belongsto-configbelongstoconfig--model)
    -   [hasMany](#hasmany-confighasmanyconfig--model)
    -   [belongsToMany](#belongstomany-configbelongstomanyconfig--model)


    

## SimpleGraphQL

- ### model (`name` : string, `options`? : [ModelOptionConfig](#modeloptionconfig) ) => [Model](#model)

  Define a Model
  
  #### Example
  ```
  SimpleGraphQL.model('User',{
    description:'User Model'
  })
  ```
  
  #### ModelOptionConfig
  ```
  type ModelOptionConfig = {
    description?:string,
    singularQuery?:boolean|Object,
    pluralQuery?:boolean|Object,
    addMutation?:boolean|Object,
    deleteMutation?:boolean|Object,
    updateMutation?:boolean|Object,
    table?:{
      defaultScope?:Object,
      scopes?:Object,
      omitNull?:boolean,
      timestamps?:boolean,
      createdAt?:string|boolean,
      updatedAt?:string|boolean,
      paranoid?:boolean,
      deletedAt?:string|boolean,
      underscored?:boolean,
      underscoredAll?:boolean,
      freezeTableName?:boolean,
      name?:{
        singular?:string,
        plural?:string,
      },
      indexes?:Array<{
        name?:string,
        type?:'UNIQUE' | 'FULLTEXT' | 'SPATIAL',
        method?:'USING' | 'USING' | 'HASH' | 'GIST' | 'GIN',
        unique?:boolean,
        concurrently?:boolean,
        fields?:Array<string | {
          attribute?:string,
          length?:number,
          order?:'ASC' | 'DESC',
          collate?:string
        }>
      }>,
      tableName?:string,
      getterMethods?:{[string]:() => any},
      setterMethods?:{[string]:(any) => void},
      instanceMethods?:{[string]:any},
      classMethods?:{[string]:any},
      schema?:string,
      engine?:string,
      charset?:string,
      comment?:string,
      collate?:string,
      rowFormat?:string,
      initialAutoIncrement?:string,
      validate?: ValidateConfig,
      hooks?:{
        beforeBulkCreate?:(Object, Object) => void | Array<(Object, Object) => void>,
        beforeBulkDestroy?:(Object) => void | Array<(Object) => void>,
        beforeBulkUpdate?:(Object) => void | Array<(Object) => void>,
        beforeValidate?:(Object, Object) => void | Array<(Object, Object) => void>,
        afterValidate?:(Object, Object) => void | Array<(Object, Object) => void>,
        validationFailed?:(Object, Object, Object) => void | Array<(Object, Object, Object) => void>,
        beforeCreate?:(Object, Object) => void | Array<(Object, Object) => void>,
        beforeDestroy?:(Object, Object) => void | Array<(Object, Object) => void>,
        beforeUpdate?:(Object, Object) => void | Array<(Object, Object) => void>,
        beforeSave?:(Object, Object) => void | Array<(Object, Object) => void>,
        beforeUpsert?:(Object, Object) => void | Array<(Object, Object) => void>,
        afterCreate?:(Object, Object) => void | Array<(Object, Object) => void>,
        afterDestroy?:(Object, Object) => void | Array<(Object, Object) => void>,
        afterUpdate?:(Object, Object) => void | Array<(Object, Object) => void>,
        afterSave?:(Object, Object) => void | Array<(Object, Object) => void>,
        afterUpsert?:(Object, Object) => void | Array<(Object, Object) => void>,
        afterBulkCreate?:(Object, Object) => void | Array<(Object, Object) => void>,
        afterBulkDestroy?:(Object) => void | Array<(Object) => void>,
        afterBulkUpdate?:(Object) => void | Array<(Object) => void>,
      }
    }
  }
  ```
  

- ### modelRef ( `name` : string ) => ModelRef

  Define a reference to the model with specify name.
  
  #### Example
  
  ```
  const UserType = SimpleGraphQL.modelRef('User')
  SimpleGraphQL.model('Tast',{
    description:'Tast Model'
  }).fields({
    owner: UserType
  })
  ```

- ### Connection

  Get the Relay Connection helper.
  
  -  **args** 
  
     Return Relay Connection args definition.
  
  -  **connectionType(`nodeType`: ModelRef ) => ConnectionType**
  
     Reference to relay ConnectionType with specify node
  
  -  **edgeType(`nodeType`: ModelRef ) => EdgeType**
  
     Reference to Relay EdgeType with specify node
  
  -  **resolve**
  
     Query the model with specify args and return the connection data.
  
     **Parameters**
   
     -   `model` **Sequelize.Model** 
     -   `args` 
         -  `after`?: string
         -  `first`?: number
         -  `before`?: string
         -  `last`?: number
         -  `condition`?: Object
         -  `include`?:Array<Object>
         -   `sort`?: Array<{`field`: string, `order`: (`"ASC"` \| `"DESC"`)}>}
   
     **Returns** 
     -   `pageInfo`: {
                    `hasPreviousPage`: boolean,
                    `hasNextPage`: boolean
                  }
     -   `edges`:Array<{
                    `node`:any,
                    `cursor`:string|number
                  }>,
     -   `count` : number
  
  #### Example
  ```
  const TodoType = SimpleGraphQL.modelRef('Todo')
  
  const Todo = SimpleGraphQL.model('Todo').fields({
    owner: UserType,
    title: {
      $type: String,
      required: true
    },
    description: String,
    completed: {
      $type: Boolean,
      required: true
    },
    dueAt: Date
  }).queries({
    dueTodos: {
      description: 'Find all due todos',
      $type: SimpleGraphQL.Connection.connectionType(TodoType),
      args: {
        ...SimpleGraphQL.Connection.args
      },
      resolve: async function (args, context, info, {Todo}) {
        return SimpleGraphQL.Connection.resolve(Todo,
          {
            ...args,
            condition: {
              completed: false,
              dueAt: {
                $lt: new Date()
              }
            }
          }
        )
      }
    }
  })
  ```
  
- ### ScalarFieldTypes

  Available values:
  
  <table style='text-align: left'>
    <tr><th>Name</th><th>GraphQL Type</th><th>DB Type</th></tr>
    <tr><td>Id</td><td>GraphQLID</td><td>Sequelize.INTEGER</td></tr>
    <tr><td>String</td><td>GraphQLString</td><td>Sequelize.STRING</td></tr>
    <tr><td>Float</td><td>GraphQLFloat</td><td>Sequelize.DOUBLE</td></tr>
    <tr><td>Int</td><td>GraphQLInt</td><td>Sequelize.INTEGER</td></tr>
    <tr><td>Boolean</td><td>GraphQLBoolean</td><td>Sequelize.BOOLEAN</td></tr>
    <tr><td>Date</td><td>GraphQLScalarTypes.Date</td><td>Sequelize.DATE</td></tr>
    <tr><td>JSON</td><td>GraphQLScalarTypes.Json</td><td>Sequelize.JSONB</td></tr>
  </table>
  
  #### Example
  ```
  const Account = SimpleGraphQL.model('Account').fields({
    name: String,
    balance: {
      $type: SimpleGraphQL.ScalarFieldTypes.Int,
      required: true
    }
  })
  ```


- ### build(`sequelize` : Sequelize, `models`: Array<Model> , `options`: BuildOptionConfig) => GraphQLSchema

  Build the GraphQL Schema
  
  #### Example
  ```
  const Account = SimpleGraphQL.model('Account').fields({
    name: String,
    balance: {
      $type: SimpleGraphQL.ScalarFieldTypes.Int,
      required: true
    }
  })
  const schema = GS.build(sequelize, [Account], {}) 
  ```
  
  #### BuildOptionConfig
  ```
  type BuildOptionConfig = {
    hooks?:Array<{
      description?: string,
      filter: (action:{type:'field'|'query'|'mutation', config:any})=>boolean,
      hook: (action:{type:'field'|'query'|'mutation', config:any},
             invokeInfo:{source?:any, args:any, context:any, info:GraphQLResolveInfo, models:{[string]:Sequelize.Model}},
             next:()=>any)=>any
    }>,
    query?:{
      viewer?:'AllQuery' | 'FromModelQuery' | QueryConfig,
    },
    mutation?:{
      payloadFields?:Array<string|{
        name:string,
        $type:LinkedFieldType,
        description?:string,
        args?:ArgsType,
        resolve: (args:{[argName: string]: any},
                  context:any,
                  info:GraphQLResolveInfo,
                  models:{[id:string]:Sequelize.Model}) => any}>
    }
  }
  ```


## Model

The model definition, include fields / links / queries / mutation / association / instance or static method configuration.

- ### fields (`fields`:{[string]: FieldType}) => Model

  Add the model base fields, and each field has a corresponding database column.
  In default, each field generate a GraphQL field, unless it config with "hidden:true".
  
  #### FieldType
  ```
  type ValidateConfig = {
    is?: [string, string] | RegExp,
    not?: [string, string],
    isEmail?: boolean,
    isUrl?: boolean,
    isIP?: boolean,
    isIPv4?: boolean,
    isIPv6?: boolean,
    isAlpha?: boolean,
    isAlphanumeric?: boolean,
    isNumeric?: boolean,
    isInt?: boolean,
    isFloat?: boolean,
    isDecimal?: boolean,
    isLowercase?: boolean,
    isUppercase?: boolean,
    notNull?: boolean,
    isNull?: boolean,
    notEmpty?: boolean,
    equals?: string | boolean |number,
    contains?: string,
    notIn?: [Array<string | boolean |number>],
    isIn?: [Array<string | boolean |number>],
    notContains?: string,
    len?: [number, number],
    isUUID?: number,
    isDate?: boolean,
    isAfter?: string,
    isBefore?: string,
    max?: number,
    min?: number,
    isCreditCard?: boolean,
    [string]: (string) => void
  }
  
  type BaseFieldType = Class<String> | Class<Number> | Class<Boolean> | Class<Date> | JSON | ModelRef |GraphQLOutputType |
    Type.ScalarFieldType | Connection.ConnectionType | Connection.EdgeType
  
  type FieldType = BaseFieldType | {
    $type:BaseFieldType,
    description?:string,
    enumValues?:Array<string>,
    default?:any,
    required?:boolean,
    hidden?: boolean,                    
    searchable?: boolean,                 
    advancedSearchable?:boolean,          
    initializable?:boolean,              
    mutable?:boolean,                    
    validate?: ValidateConfig,
    column?:{
      type:Sequelize.DataType | {BINARY:Sequelize.DataType} | (number) =>Sequelize.DataType | (number, number) => Sequelize.DataType,
      allowNull?:boolean,
      defaultValue?:any,
      unique?:boolean,
      primaryKey?:boolean,
      field?:string,
      autoIncrement?:boolean,
      comment?:string,
      references?:{
        model:string,
        key?:string,
        deferrable?:string
      },
      validate?: ValidateConfig,
      onUpdate?:'CASCADE' | 'RESTRICT' | 'SET DEFAULT' | 'SET NULL' | 'NO ACTION',
      onDelete?:'CASCADE' | 'RESTRICT' | 'SET DEFAULT' | 'SET NULL' | 'NO ACTION',
      get?:()=>any,
      set?:(any) =>void
    }
  }
  ```
  

- ### links (`links`:{[string]: LinkedFieldConfig}) => Model 

  Add the model link fields, and each link generate a GraphQL field but no corresponding database column.
  
  #### LinkedFieldConfig
  ```
  type LinkedFieldType = Class<String> | Class<Number> | Class<Boolean> | Class<Date> | JSON | GraphQLOutputType |
    ModelRef | Type.ScalarFieldType | Connection.ConnectionType | Connection.EdgeType | Array<LinkedFieldType> | {
    [string]:LinkedFieldType,
    $type?:LinkedFieldType,
    required?:boolean,
    description?:string,
    args?:{[string]:LinkedFieldType},
    resolve?: (source:any, args:{[string]: any},
               context:any,
               info:GraphQLResolveInfo,
               models:{[string]:Sequelize.Model}) => any
  }
  

  type ArgsType = {[string]:LinkedFieldType}
  
  type LinkedFieldConfig = {
    $type:LinkedFieldType,
    description?:string,
    args?:ArgsType,
    resolve: (source:any, args:{[string]: any},
              context:any,
              info:GraphQLResolveInfo,
              models:{[string]:Sequelize.Model}) => any
  }
  ```

- ### queries (`queries`:{[string]:QueryConfig}) => Model

  Add the GraphQL query methods.
  
  #### QueryConfig
  ```
  type QueryConfig ={
    $type:LinkedFieldType,
    description?:string,
    config?:any,
    args?:ArgsType,
    resolve: (args:{[string]: any},
              context:any,
              info:GraphQLResolveInfo,
              models:{[string]:Sequelize.Model}) => any
  }
  ```

- ### mutations (`mutations`:{[string]:MutationConfig}) => Model

  Add the GraphQL mutation methods.
  
  #### MutationConfig
  ```
  type MutationConfig ={
    description?:string,
    config?:any,
    inputFields:ArgsType,
    outputFields:{[string]:LinkedFieldType},
    mutateAndGetPayload:(args:{[string]: any},
                         context:any,
                         info:GraphQLResolveInfo,
                         models:{[string]:Sequelize.Model}) => any
  }
  ```
  

- ### methods (`methods`:{[string]:any}) => Model

  Add instance method to current Model.

- ### statics (`statics`:{[string]:any}) => Model

  Add statics method to current Model.

- ### hasOne (`config`:HasOneConfig) => Model

  Add [HasOne](http://docs.sequelizejs.com/en/latest/docs/associations/#hasone) relations to current Model.
  
  #### HasOneConfig
  ```
  type HasOneConfig ={
    target: string,
    hidden?: boolean,
    options?: {
      hooks?: boolean,
      as?:string|Object,
      foreignKey?:string|Object,
      onDelete?: 'SET NULL' | 'CASCADE' | 'RESTRICT' | 'SET DEFAULT' | 'NO ACTION',
      onUpdate?: 'SET NULL' | 'CASCADE' | 'RESTRICT' | 'SET DEFAULT' | 'NO ACTION',
      constraints?:boolean
    }
  }
  ```


- ### belongsTo (`config`:BelongsToConfig) => Model

  Add [BelongsTo](http://docs.sequelizejs.com/en/latest/docs/associations/#belongsto) relations to current Model.
  
  #### BelongsToConfig
  ```
  type BelongsToConfig = {
    target: string,
    hidden?: boolean,
    options?: {
      hooks?: boolean,
      as?:string|Object,
      foreignKey?:string|Object,
      onDelete?: 'SET NULL' | 'CASCADE' | 'RESTRICT' | 'SET DEFAULT' | 'NO ACTION',
      onUpdate?: 'SET NULL' | 'CASCADE' | 'RESTRICT' | 'SET DEFAULT' | 'NO ACTION',
      constraints?:boolean
    }
  }
  ```

- ### hasMany (`config`:HasManyConfig) => Model 

  Add [HasMany](http://docs.sequelizejs.com/en/latest/docs/associations/#one-to-many-associations) relations to current Model.
  
  #### HasManyConfig
  ```
  type HasManyConfig = {
    target: string,
    hidden?: boolean,
    options?: {
      hooks?: boolean,
      as?:string|Object,
      foreignKey?:string|Object,
      scope?:Object,
      onDelete?: 'SET NULL' | 'CASCADE' | 'RESTRICT' | 'SET DEFAULT' | 'NO ACTION',
      onUpdate?: 'SET NULL' | 'CASCADE' | 'RESTRICT' | 'SET DEFAULT' | 'NO ACTION',
      constraints?:boolean,
      sort?:Array<{field:string, order:'ASC'|'DESC'}>
    }
  }
  ```

- ### belongsToMany (`config`:BelongsToManyConfig) => Model

  Add [BelongsToMany](http://docs.sequelizejs.com/en/latest/docs/associations/#belongs-to-many-associations) relations to current Model.
  
  #### BelongsToManyConfig
  ```
  type BelongsToManyConfig ={
    target: string,
    hidden?: boolean,
    options?: {
      hooks?: boolean,
      through?:string | {
        model:string,
        scope?:Object,
        unique?:boolean
      },
      as?:string,
      foreignKey?:string|Object,
      otherKey?:string|Object,
      scope?:Object,
      timestamps?:boolean,
      onDelete?: 'SET NULL' | 'CASCADE' | 'RESTRICT' | 'SET DEFAULT' | 'NO ACTION',
      onUpdate?: 'SET NULL' | 'CASCADE' | 'RESTRICT' | 'SET DEFAULT' | 'NO ACTION',
      constraints?:boolean
    }
  }
  ```
