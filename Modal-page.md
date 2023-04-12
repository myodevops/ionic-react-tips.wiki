# Modal page in Ionic React

This is the source code of an IonItem component with its own modal page, called by clicking on it.

```tsx
import { useState } from 'react';
import { IonItem, IonModal, IonHeader, 
         IonToolbar, IonButtons, IonButton,
         IonTitle, IonContent, IonGrid, IonRow, 
         IonCol, IonIcon, IonLabel } from '@ionic/react';

const ModalExample: React.FC = () => {
    const [isOpen, setIsOpen] = useState(false);
    return (
        <>
            <IonItem button detail={true} onClick={() => setIsOpen(true)}>
                <IonGrid>
                    <IonRow>
                        <IonCol size="auto">
                            <IonIcon name="logo-ionic"></IonIcon>
                        </IonCol>
                        <IonCol>
                            <IonLabel>
                                <h3>TEST</h3>
                                <p>Test</p>
                            </IonLabel>
                        </IonCol>
                    </IonRow>
                </IonGrid>
            </IonItem>
            <IonModal isOpen={isOpen}>
                <IonHeader>
                    <IonToolbar>
                        <IonButtons slot="start">
                            <IonButton onClick={() => setIsOpen(false)}>Cancel</IonButton>
                        </IonButtons>
                        <IonTitle>Modal</IonTitle>
                        <IonButtons slot="end">
                            <IonButton onClick={() => {
                                // Do something
                                setIsOpen(false);
                            }
                            }>OK</IonButton>
                        </IonButtons>
                    </IonToolbar>
                </IonHeader>
                <IonContent className="ion-padding">
                    <p>
                        Lorem ipsum dolor sit amet consectetur adipisicing elit. Magni illum quidem recusandae ducimus quos
                        reprehenderit. Veniam, molestias quos, dolorum consequuntur nisi deserunt omnis id illo sit cum qui.
                        Eaque, dicta.
                    </p>
                </IonContent>
            </IonModal>
        </>
    );
};

export default ModalExample;
```

### Explanation
`import { useState } from 'react';`
<br />Needed for using the hooks

`const [isOpen, setIsOpen] = useState(false);`
<br />Definition of the functionality for view or hide the modal page

`<IonItem button detail={true} onClick={() => setIsOpen(true)}>`
<br />Make the IonItem clickable and the event onClick show the modal page

`<IonModal isOpen={isOpen}>`
<br />Definition of the modal page and its showing status

`<IonButton onClick={() => setIsOpen(false)}>Cancel</IonButton>`
<br />IonButton on header for only hidding the modal page

                            <IonButton onClick={() => {
                                // Do something
                                setIsOpen(false);
                            }
