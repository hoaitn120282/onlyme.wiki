You have two way to do this, please see detail as below
### Case 1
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
### Case 2
```
favColors: {
    type: Sequelize.STRING,
    allowNull: false,
    get() {
        return this.getDataValue('favColors').split(';')
    },
    set(val) {
       this.setDataValue('favColors',val.join(';'));
    },
}
```