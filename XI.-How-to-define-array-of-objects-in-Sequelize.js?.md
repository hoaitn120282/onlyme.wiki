## For MySQL, please see detail as below:
#### Case 1
```
    yourArrayFieldName: { 
        type: DataTypes.STRING, 
        get: function() {
            return JSON.parse(this.getDataValue('yourArrayFieldName'));
        }, 
        set: function(val) {
            return this.setDataValue('yourArrayFieldName', JSON.stringify(val));
        }
    }
```
#### Case 2
```
yourArrayFieldName: {
    type: Sequelize.STRING,
    allowNull: false,
    get() {
        return this.getDataValue('yourArrayFieldName').split(';')
    },
    set(val) {
       this.setDataValue('yourArrayFieldName',val.join(';'));
    },
}
```
## For Postgres SQL, please see as below:
```
yourArrayFieldName: Sequelize.ARRAY(Sequelize.[DATA TYPE])
```
[Read more about Data Type](http://docs.sequelizejs.com/variable/index.html#static-variable-DataTypes)