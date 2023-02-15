## Différences entre React et React Native

* React Native est une librairie faite pour créer des applications mobiles natives sur iOS, Android et peut même être exporter sur web, contrairement à React ou c'est simplement pour des applications webs.
* React Native n'a pas de composant de base de Web comme React pour son markup. Par exemple on ne va plus pouvoir utiliser de `<div></div>`, ce qui le remplace sont les `<View></View>`, puisque les composants ne sont plus directement compilés en éléments DOM comme sur React, mais en élément natif à Adroid et iOS. Il n'y a ainsi plus aussi de `<p></p>` c'est remplacer par `<Text></Text>`. C'est aussi le cas pour toutes les autres balises web normales.
```jsx
const FormInput = ({labelValue, placeholder='Placeholder...', iconComponent, ...rest}: FormInputProps & TextInputProps) => {
  return (
    <View style={styles.inputContainer}>
        <View style={styles.inputIcon}>
            { iconComponent }
        </View>
        <TextInput
            value={labelValue}
            style={styles.inputText}
            numberOfLines={1}
            placeholder={placeholder}
            {...rest}
        />
    </View>
  )
}
```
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

## Créer un projet React Native avec Firebase et TypeScript

Pour les débutants, il est recommandé d'utiliser [Expo](https://expo.dev), une librairie qui facilite le fait de build et de tester sur android et iOS son application.

Pour faire une installation propre, si l'on sait que nous allons utiliser Firebase pour notre application, il est recommandé de faire l'installation avec cette commande :
```
npx create-react-native-app -t with-dev-client
```
ce qui va créer un projet prêt avec les fichiers sources natifs iOS et android. Ce qui permettra d'initialiser Firebase de manière plus propre plus tard. Ensuite il faut installer TypeScript dans le projet, pour cela, il suffit de créer un fichier tsconfig.json avec la commande suivante `touch tsconfig.json` ensuite, nous pouvons simplement exécuter la commande suivante puis installer les dependencies de typescript : `npx expo start`

## React Onboarding
https://www.npmjs.com/package/react-native-onboarding-swiper

## Animations en React Native
https://www.codexpedia.com/react-native/react-native-button-press-animation/

## React Navigation 
https://reactnavigation.org

## Linear Gradients
https://docs.expo.dev/versions/latest/sdk/linear-gradient/#colors

## Renui
https://reactnativeelements.com