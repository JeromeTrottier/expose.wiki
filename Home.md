#React Native

## Différences entre React et React Native

* React Native est une librairie faite pour créer des applications mobiles natives sur iOS, Android et peut même être exporter sur web, contrairement à React ou c'est simplement pour des applications webs.
* React Native n'a pas de composant de base de Web comme React pour son markup. Par exemple on ne va plus pouvoir utiliser de `<div></div>`, ce qui le remplace sont les `<View></View>`, puisque les composants ne sont plus directement compilés en éléments DOM comme sur React, mais en élément natif à Adroid et iOS.
* Pour styliser les éléments de son application, nous ne pouvons plus utiliser de fichiers CSS ou SCSS comme sur React, étant donné que ce n'est plus du Web, React Native a un autre système très similaire qui suffit de créer un object JavaScript de la classe StylesSheet et d'y mettre ses styles un peu comme en CSS, mais certaines propriétés ne sont pas disponibles comme le `gap` d'un `flex` par exemple.
```ts
const styles = StyleSheet.create({
    buttonContainer: {
        alignItems: 'center',
        justifyContent: 'center',
        marginTop: 10,
        padding: 10,
        width: windowWidth - 100,
        height: windowHeight / 15,
        borderRadius: 50
    },
    buttonText: {
        fontSize: 18,
        fontWeight: 'bold',
        color: '#fff',
    }
})
```