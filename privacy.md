---
title: Datenschutzerklaerung
---

# Datenschutzerklaerung

Verantwortlich: Philipp Andreas Lenz, philipp.andreas.lenz@gmail.com

## Zweck der Anwendung

Health Cockpit ist eine private, selbst betriebene Anwendung mit einem einzigen Nutzer: dem Betreiber. Sie liest dessen eigene Gesundheitsdaten aus dessen Google-Health-Konto und stellt sie ihm dar. Es gibt keine weiteren Nutzer und kein Nutzerkonto.

## Welche Daten gelesen werden

Ausschliesslich lesend ueber die Google Health API, nur nach ausdruecklicher Einwilligung des Betreibers: Naehrwerte, Koerpermesswerte, Aktivitaet, Schlaf sowie EKG- und Rhythmusdaten. Zusaetzlich die E-Mail-Adresse des Google-Kontos zur Zuordnung. Es werden keine Daten geschrieben, geaendert oder geloescht.

## Speicherung

Die Anwendung laeuft als Cloudflare Worker im Cloudflare-Konto des Betreibers. Gespeichert werden dort ausschliesslich die OAuth-Token, die fuer den Zugriff noetig sind. Gesundheitsdaten werden nicht dauerhaft gespeichert, sondern bei jeder Abfrage frisch abgerufen.

## Weitergabe

Es findet keine Weitergabe an Dritte statt. Keine Auswertung zu Werbezwecken, kein Verkauf, keine Zusammenfuehrung mit anderen Datenbestaenden.

## Widerruf

Der Zugriff kann jederzeit widerrufen werden unter https://myaccount.google.com/permissions . Danach sind keine weiteren Abfragen moeglich. Die gespeicherten Token koennen im Cloudflare-Konto geloescht werden.
