Ég skrifaði þetta í umræðuþráð í leikjahönnunaráfanga sem ég var í sem var að megninu tekinn í forritunarmálinu Python með pygame library-inu. Ég er með nokkra fleiri svona sem ég mun láta hérna inn líka. **Grunnþekking á python og pygame er þörf til að skilja hvað er ég er að tala um.**  

**Pygame og Event-ar - _GenericEvent_**  
Þið sem eruð að nota pygame kannist vonandi við eventa. Það er í raun mjög erfitt að forrita án þess að nota þá. Þið sem eruð ekki að nota pygame eigið líka að kannast við þá þar sem eventar er grunnur í tölvuleikjahönnun yfir höfuð. Þið ættuð að þekkja hefðbundnu leiðina til þess að sækja eventa í game loopunni:  

    SONG_EVENT = USEREVENT+1
    while True:
        ...
        for event in pygame.event.get():
            ...
            if event.type == SONG_EVENT:
                print("Play song!")
        ...

En það er eitt stórt vandamál við þessa aðferð: Pygame styður bara **9 **userevent. Þetta er ekki nærri því nógu mikið ef þú ert að fara að gera einhvern stærri leik. Ég nota event svo mikið að í raun er mest af vinnslunni að fara fram þar. Það er samt ein lausn við þessum mjög takmörkuðu eventum. Þegar þú setur event er hægt að gefa því alls konar mismunandi attributes, eins og til dæmis _' `code`'_:  

    pygame.event.post(pygame.event.Event(SONG_EVENT, code='songStart',))

Þessi attribute eru kölluð **kwargs**, eða keyword arguments. Oftast eru þessi kwargs rituð niður svona: ****kwargs**. Þetta er síðan hægt að sækja innan í event loopinu með því að nota _event.code _innan í event loopunni.  

    while True:
        ...
        for event in pygame.event.get():
            ...
            if event.type == SONG_EVENT and event.code == 'songStart':
                print("Play song!")
        ...

**OK, en hvað getum við notað þetta í?**  
Mín aðferð til að komast framhjá því að hafa einungis 9 userevent er að hafa bara einn event, `g_enericEvent_`, og nota síðan `_event.code_` til þess að geyma hvað ég vil að þetta event geri. Event queue-ið í pygame styður það að hafa mörg event af sömu tegund í einu svo það er ekki vandamál. Ef ég geri þetta lítur kóðinn hjá okkur svona út:  

    genericEvent = USEREVENT+1
    pygame.event.post(pygame.event.Event(genericEvent, code='songStart',))
    while True:
        ...
        for event in pygame.event.get():
            ...
            if event.type == genericEvent:
                if event.code == 'songStart':
                    print("Play song!")
                elif event.code == 'songEnd':
                    print("Stop song!")
        ...

**Lokaorð**  
Ég tel að það að gera _`genericEvent` _ætti alltaf að vera notað fyrir öll event sem þú getur. Þegar þú ert með fleiri týpur af eventum ætti þetta líka að spara smá tíma í kóðanum við að fara gegnum allar þessar if-setningar. En hvaða aðrar týpur af eventum er ég að tala um? Nefnilega tvær: _`DelayedEvent` _og `_Timers_`.  
Endilega skellið inn einhverjum ummælum ef þið lumið á fleiri pygame brögðum eða ef ykkur finnst ég hafa rangt fyrir mér :)  

Næsta hluta af þessari seríu er hægt að finna hér:  
[**PYGAME OG EVENTS 2: DELAYEDGENERICEVENT**](https://gudninathan.blogspot.is/2017/08/pygame-og-events-2-delayedgenericevent.html)