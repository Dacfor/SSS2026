# immagine di partenza: nginx va bene per servire file statici
FROM nginx:alpine

# cartella di lavoro: dove nginx cerca i file del sito
WORKDIR /usr/share/nginx/html

# copio la pagina nel container
COPY index.html .

# porta esposta dal container
EXPOSE 80

# nginx in foreground: in un container il processo principale non deve uscire
CMD ["nginx", "-g", "daemon off;"]