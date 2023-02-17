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

## [React Onboarding](https://www.npmjs.com/package/react-native-onboarding-swiper)

C'est une librairie pour React Native qui permet de faire créer très rapidement un système de onboarding (ou tutoriel) lors de la première ouverture de l'application.

Pour créer le composant il faut absolument lui passer un props `pages` qui un objet contenant les différentes pages du tutoriel.
Chaque page est un objet et doit avoir 4 propriétés : le backgroundColor, l'image que nous voulons afficher, le titre et la description de la page.

La librairie permet aussi d'autres modifications optionnelles comme la possibilité de changer le titre des boutons, changer comment les boutons fonctionnent (leurs passer des fonctions) et bien d'autres. Voici un exemple de ca à quoi cela peut ressembler en code : 

```jsx
<Onboarding
        onSkip={() => navigation.navigate("Login")}
        onDone={() => navigation.navigate("Login")}
        nextLabel="Suivant"
        skipLabel="Passer"
        bottomBarHighlight={false}
        transitionAnimationDuration={400}
        pages={[
            {
                backgroundColor: 'pink',
                image: <Image />,
                title: 'Onboarding',
                subtitle: 'Salut'
            },
            {
                backgroundColor: 'blue',
                image: <Image />,
                title: 'Onboarding',
                subtitle: 'Coucou'
            },
            {
                backgroundColor: '#fff',
                image: <Image />,
                title: 'Onboarding',
                subtitle: ' Bonjour'
            },
        ]}
    />
``` 


## Animations en React Native

Pour animer des éléments en React Native, il faut utiliser l'API donné par React Native. Le `Animated` API.

Si par exemple nous voulons animer un bouton lorsque l'on clique dessus voici la démarche à prendre : 

Premièrement il faut déclarer une valeur qui va prendre compte de la valeur courante ce que nous voulons animer. Si par exemple nous voulons animer la taille du bouton nous pourrions créer une variable du style : `const animatedButtonSize = new Animated.Value(1);`

Ici nous initialisons la valeur de la taille à 0.

Ensuite il faut écrire 2 fonctions qui vont contrôler cette valeur lorsque nous cliquons et relâchons le bouton. Pour faire cela, il suffit de lier ces 2 fonctions aux propriétés onPressIn={} et onPressOut={} du bouton.

Une fonction pour contrôler la valeur en utilisant la fonction spring() de la classe Animated ressemblerait à ça : 
```jsx
const onPressIn = () => {
        Animated.spring(animatedButtonScale, {
            toValue: 1.5,
            useNativeDriver: true,
        }).start();
    };
``` 
[Source](https://www.codexpedia.com/react-native/react-native-button-press-animation/)

Pour finir, il suffit de lier notre variable `animatedButtonSize` au style du bouton.
De la manière suivante : 

```jsx
<Button
    style={{transform: [{scale: animatedButtonSize}]}}
/>
```

## [React Navigation](https://reactnavigation.org)

React Navigation est une autre librairie tierce qui permet de créer une navigation fluide d'une application React Native

Cette librairie permet donc de créer facilement des éléments comme une navigation rapide dans le bas de l'application ou une navigation à Stack très facilement.

Pour un exemple de navigation rapide du bas voici: 

```jsx
const TabStack = createBottomTabNavigator<RootTabParamList>();

<TabStack.Navigator>
        <TabStack.Screen 
          name='Home' 
          component={HomeScreen}
          options={({ navigation }: HomeTabScreenProps) => ({
            tabBarShowLabel: false,
            tabBarIcon: ({color, size}) => (
              <Icon name='home' color={color} size={30}/>
            ),
          })}
        />
        <TabStack.Screen 
          name='SearchStack' 
          component={SearchStack}
          options={({ navigation }: SearchTabScreenProps) => ({
            tabBarShowLabel: false,
            tabBarIcon: ({color, size}) => (
              <Icon name='search' color={color} size={30}/>
            ),
          })}
        />
        <TabStack.Screen 
          name='Profile' 
          component={ProfileScreen} 
          options={({ navigation }: ProfileTabScreenProps) => ({
            tabBarShowLabel: false,
            tabBarIcon: ({color, size}) => (
              <Icon name='user-alt' type='font-awesome-5' color={color}/>
            ),
          })}
          initialParams={{userID: user?.user.userID}}
        />
</TabStack.Navigator>
```
Il y a beaucoup de choses à détaillé dans ce snippet de code.
Premièrement, pour démarrer une navigation, il faut initialiser un composant dans ce cas-ci un `bottomTabNavigator` que j'ai appelé TabStack.
Ensuite nous pouvons créer le navigateur en déclarant un composant `<[LeNomDeVotreNavigateur].Navigator></[LeNomDeVotreNavigateur].Navigator>`

C'est à l'intérieur de ce navigateur que vous allez pouvoir y insérer les options de navigations que vous voulez avoir qu'on appelle plus communément **Screens** dans le monde du développement mobile. Pour chacun de vos Screens vous allez devoir lui passer un nom ainsi que le composant qui va s'afficher lorsque vous aller naviguer à ce screen en particulier. D'autres options sont à votre disposition pour modifier l'icône qui représente cette option dans la navigation du bas ou d'autres choses.

Pour contrôler manuellement comment naviguer à un Screen ou l'autre à l'intérieur de composants par exemple, un hook nous est donné par React Navigation : `useNavigation()` à l'aide de ce hook nous pourrions avoir un bouton qui navigue au screen de recherche par exemple de cette manière : 

```jsx
const nav = useNavigation();

return (

    <Button 
        onPress={() => nav.navigate('Search')}  // Ici on assume que le screen de recherche se nomme `'Search'`.
    />
}

```

## [Linear Gradients](https://docs.expo.dev/versions/latest/sdk/linear-gradient/#colors)

Un package d'expo nous permet de créer des Linear Gradients qui n'est pas supporté de base en React Native.

Voici un exemple de comment l'utiliser: 

```jsx
<LinearGradient
      colors={['rgba(255,255,255,0.6)', 'transparent']}
      style={styles.gradient}
/>
```

LinearGradient est un composant que l'on doit mettre dans JSX, ensuite nous pouvons simplement lui donner les 2 couleurs sur lesquelles nous souhaitons transitionner. 

Il est aussi possible de lui un start point et un end point pour décider si où le Linear Gradient devrait commencer et finir.

## [Rneui](https://reactnativeelements.com) ou React Native elements UI

C'est une librairie polyvalente de React Native qui nous donne accès à des composants préfaits, des icônes, des fonctionnalités, etc.

Je m'en suis servi majoritairement pour des icônes de cette manière : 

```jsx
<Icon
    name='user'
    type='font-awesome-5'
    solid={true}
/>
```

Lorsque la bibliothèque est installé, il suffit de passé le nom de l'icône que nous voulons ainsi que le nom du fournisseur de l'icône. D'autres profs sont disponible comme la taille de l'icône, sa couleur, s'il est solide ou non, etc.

Vous pouvez trouver la liste des icônes disponible en suivant ce lien : https://oblador.github.io/react-native-vector-icons/
